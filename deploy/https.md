---
title: "Configuring HTTPS"
layout: default
parent: "Deployment"
nav_order: 3
---

# HTTPS Configuration

- [HTTPS Configuration](#https-configuration)
  - [(A) NGINX Proxy Companion](#a-nginx-proxy-companion)
    - [Client IP Addresses and Rate Limiting](#client-ip-addresses-and-rate-limiting)
    - [Sample Cadmus Docker Compose](#sample-cadmus-docker-compose)
    - [Defining A-Records](#defining-a-records)
      - [Configuring DNS](#configuring-dns)
  - [(B) Alternative Method](#b-alternative-method)
    - [Getting a Certificate](#getting-a-certificate)
    - [Passing Certificates to the API](#passing-certificates-to-the-api)
    - [Passing Certificates to the Frontend](#passing-certificates-to-the-frontend)
  - [(C) Using Your Certificate](#c-using-your-certificate)
    - [C1 - Proxy](#c1---proxy)
    - [C2 - Cadmus](#c2---cadmus)
    - [C3. Start Proxy](#c3-start-proxy)

Here you can find various procedures for configuring HTTPS in your VM. Once HTTPS works, also review the [security](security) page, which covers HSTS, security headers, forwarded headers and the other security settings. Procedures (A) and (B) use LetsEncrypt to get a certificate, while procedure (C) is a variant of (A) which can be used when you already have your own certificate file (typically `yourdomain.crt` and `yourdomain.key` files).

> ⚠️ When getting your own certificate, ensure that it's a SAN certificate, i.e. that it allows subdomains too. This is required because you will typically have a single certificate for both the web application and its backend API, and the backend API is usually accessible at a subdomain. For instance, you might have `mydomain.edu` for the web application, and `api.mydomain.edu` for the backend API.

## (A) NGINX Proxy Companion

This procedure can be used whenever you want to configure a Docker-based NGINX reverse proxy. This will:

- map each domain/subdomain to any specific container you want to expose from your Docker compose stack.
- automatically get and manage LetsEncrypt certificates for all of them.

You can place your files where you want; usually I create a `/stacks` folder and then inside it a folder for each compose script. So in this case I would have:

- `/stacks/nginx-proxy` for the NGINX proxy script.
- `/stacks/cadmus-__PRJ__` for the Cadmus script (as usual, `__PRJ__` here stands for your own Cadmus project name). This also includes `env.js` modified to point to the correct base API URL. See [Cadmus app setup](setup) for more.

▶️ (1) **Create a Docker Network**: create a Docker network that your services and the NGINX proxy will use to communicate with each other. You can create a network with the following command:

```bash
docker network create --subnet 172.30.0.0/16 nginx-proxy
```

To check the network: `docker network ls`.

> The explicit subnet is optional, but it makes the addresses of the containers in this network predictable: this is required by APIs which must know the address of the proxy, e.g. for rate limiting (see [below](#client-ip-addresses-and-rate-limiting)). Pick any private subnet not used by other networks in your host; if the network already exists, get its subnet with `docker network inspect nginx-proxy -f '{{(index .IPAM.Config 0).Subnet}}'`.

▶️ (2) **Set Up NGINX Proxy**: create a new Docker Compose file for the NGINX proxy. This will use the `jwilder/nginx-proxy` image, which automatically generates reverse proxy configurations for your services. To use SSL, you can use the `jrcs/letsencrypt-nginx-proxy-companion` Docker image to automatically create and manage your SSL certificates:

- 📁 `stacks/nginx-proxy/docker-compose.yml`

```yaml
services:
  nginx-proxy:
    image: nginxproxy/nginx-proxy
    container_name: nginx-proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - conf:/etc/nginx/conf.d
      - vhost:/etc/nginx/vhost.d
      - html:/usr/share/nginx/html
      - certs:/etc/nginx/certs:ro
      - /var/run/docker.sock:/tmp/docker.sock:ro
    restart: always

  acme-companion:
    image: nginxproxy/acme-companion
    container_name: nginx-proxy-le
    depends_on:
      - nginx-proxy
    environment:
      - NGINX_PROXY_CONTAINER=nginx-proxy
      - DEFAULT_EMAIL=daniele.fusi@unive.it
    volumes:
      - vhost:/etc/nginx/vhost.d
      - html:/usr/share/nginx/html
      - certs:/etc/nginx/certs
      - acme:/etc/acme.sh
      - /var/run/docker.sock:/var/run/docker.sock:ro
    restart: always

volumes:
  conf:
  vhost:
  html:
  certs:
  acme:

networks:
  default:
    name: nginx-proxy
    external: true
```

> This setup will expose port 80 (and 443 for SSL) to the outside world, and automatically route traffic to the correct service based on the domain name used to access your server. It uses Docker labels to determine which service a request should be routed to, so you need to add a `VIRTUAL_HOST` environment variable to each of your services with the domain name for that service, as explained below.

You can now start the nginx container in the `nginx-proxy` directory:

```bash
docker compose up -d
```

To confirm this, run `docker ps`. You should see two running containers, named `nginx-proxy`, and `nginx-proxy-le`.

> 💡 For each proxied service with a certificate, nginx-proxy redirects HTTP to HTTPS and adds the HSTS header (`max-age=31536000`) by default. See [security](security#reverse-proxy) to customize this, to add security headers, and to hide the NGINX version.

▶️ (3) **Configure Your Services** connecting them to the newly created network and linking each service to a subdomain. In your `docker-compose.yml` file, make sure each of your services is connected to the `nginx-proxy` network and add under `environment:`a list of variables like this:

- 📁 `stacks/cadmus-PRJ/docker-compose.yml`

```yaml
services:
  # for each service:
  your-service:
    image: your-service-image
    restart: unless-stopped
    # ...
    # link to subdomain
    environment:
      # for ASP.NET API use this (plain HTTP: HTTPS is provided by the proxy):
      - ASPNETCORE_URLS=http://+:8080
      # optionally add also the port, e.g. for API typically:
      # - VIRTUAL_PORT=8080 or whatever
      # or for app typically:
      # - VIRTUAL_PORT=80
      # each service has its subdomain
      - VIRTUAL_HOST=servicesubdomain.mydomain.com
      - LETSENCRYPT_HOST=servicesubdomain.mydomain.com
      - LETSENCRYPT_EMAIL=yourEmailAddress
    # connect the service
    networks:
      - nginx-proxy

# at the end, define the network:
networks:
  nginx-proxy:
    external: true
```

> The proxy reaches your services via the `nginx-proxy` Docker network, so there is no need to publish their ports (the `ports` section). If you publish them, e.g. for diagnostic purposes, bind them to localhost only (like `127.0.0.1:5003:8080`), so that they cannot be reached from the outside bypassing the proxy.

▶️ (4) **Start Your Services**: Start your services with `docker compose up -d`.

### Client IP Addresses and Rate Limiting

Behind the proxy, an API receives all the requests from the proxy container, so it sees the IP address of the proxy (e.g. `172.30.0.2`) rather than that of the client, and the `http` scheme rather than `https`. The proxy adds the real client address and scheme to the `X-Forwarded-For` and `X-Forwarded-Proto` headers of each request, but the API must trust these headers only when coming from the proxy; otherwise anyone could send fake headers, e.g. to evade the rate limit.

Cadmus APIs trust these headers when they come from private networks, which include all the Docker networks, so they work with this setup out of the box. You can restrict trust to the proxy network only (set this in the API service of your `docker-compose.yml`):

```yml
environment:
  # ...
  # trust forwarded headers only from the proxy network (as created above)
  - FORWARDEDHEADERS__KNOWNNETWORKS__0=172.30.0.0/16
```

This matters especially for **rate limiting**: if the API partitions its quota by IP address and does not see the client address, all the users share a single quota, which is quickly exhausted, and users get unexpected 429 (Too Many Requests) errors. See [forwarded headers](security#forwarded-headers) and [rate limiting](security#rate-limiting) for all the settings, and for how to check that it works.

> Note that the web app containers (NGINX serving the static Angular files) are not involved: the browser loads the app from its container, but then calls the API directly at the URL set in `env.js` (`apiUrl`), which goes through the proxy to the API container.

### Sample Cadmus Docker Compose

Here is a full sample (passwords and other sensitive data have been replaced by `...`):

```yml
services:
  # MongoDB
  cadmus-PRJ-mongo:
    image: mongo
    container_name: cadmus-PRJ-mongo
    restart: unless-stopped
    environment:
      - MONGO_DATA_DIR=/data/db
      - MONGO_LOG_DIR=/dev/null
    command: mongod --logpath=/dev/null
    ports:
      - 127.0.0.1:27017:27017
    volumes:
      - mongo-vol:/data/db
    networks:
      - nginx-proxy

  # PostgreSQL
  cadmus-PRJ-pgsql:
    image: postgres
    container_name: cadmus-PRJ-pgsql
    restart: unless-stopped
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=postgres
    ports:
      - 127.0.0.1:5432:5432
    volumes:
      - pgsql-vol:/var/lib/postgresql/data
    networks:
      - nginx-proxy

  # Cadmus PRJ API
  cadmus-PRJ-api:
    image: vedph2020/cadmus-PRJ-api:0.0.1
    container_name: cadmus-PRJ-api
    restart: unless-stopped
    # optional (the proxy uses the Docker network)
    ports:
      - 127.0.0.1:5003:8080
    depends_on:
      - cadmus-PRJ-mongo
      - cadmus-PRJ-pgsql
      - cadmus-biblio-api
    environment:
      - ASPNETCORE_URLS=http://+:8080
      - CONNECTIONSTRINGS__DEFAULT=mongodb://cadmus-PRJ-mongo:27017/{0}
      - CONNECTIONSTRINGS__AUTH=Server=cadmus-PRJ-pgsql;port=5432;Database={0};User Id=postgres;Password=postgres;Include
      - CONNECTIONSTRINGS__INDEX=Server=cadmus-PRJ-pgsql;port=5432;Database={0};User Id=postgres;Password=postgres;Include Error Detail=True
      - STOCKUSERS__0__PASSWORD=...
      - JWT__SECUREKEY=...
      - ALLOWEDORIGINS__0=https://cadmus-PRJ.YOURDOMAIN
      - SEED__DELAY=25
      - SEED__ITEMCOUNT=5
      - MESSAGING__APIROOTURL=https://cadmus-PRJ-api.YOURDOMAIN/
      - MESSAGING__APPROOTURL=https://cadmus-PRJ.YOURDOMAIN/
      - MESSAGING__SUPPORTEMAIL=...
      # LetsEncrypt
      - VIRTUAL_HOST=cadmus-PRJ-api.YOURDOMAIN
      - VIRTUAL_PORT=8080
      - LETSENCRYPT_HOST=cadmus-PRJ-api.YOURDOMAIN
      - LETSENCRYPT_EMAIL=...
    networks:
      - nginx-proxy

  # Cadmus PRJ App
  cadmus-app:
    image: vedph2020/cadmus-PRJ-app:0.0.1
    container_name: cadmus-PRJ-app
    # optional (the proxy uses the Docker network)
    ports:
      - 127.0.0.1:4200:80
    depends_on:
      - cadmus-PRJ-api
    environment:
      - VIRTUAL_HOST=cadmus-PRJ.YOURDOMAIN
      - VIRTUAL_PORT=80
      - LETSENCRYPT_HOST=cadmus-PRJ.YOURDOMAIN
      - LETSENCRYPT_EMAIL=...
    volumes:
      - /dockers/cadmus-PRJ/env.js:/usr/share/nginx/html/env.js
    networks:
      - nginx-proxy

volumes:
  mongo-vol:
  pgsql-vol:

# all services connected to the nginx-proxy network
networks:
  nginx-proxy:
    external: true
```

### Defining A-Records

In the context of Docker and NGINX reverse proxy, the `VIRTUAL_HOST` environment variable in your Docker Compose configuration is used to route requests to the correct container based on the hostname in the HTTP request. This means that if a request comes in for `service1.your-domain.com`, it will be routed to the `service1` container, and if a request comes in for `service2.your-domain.com`, it will be routed to the `service2` container.

This works well for local testing and development, but for it to work on the public internet, you need to set up DNS records for each subdomain, pointing to the public IP address of your server. This is because when someone tries to visit `service1.your-domain.com`, their browser needs to know which server to send the request to, and it gets this information from the DNS records for that subdomain.

So, in summary, while you can freely define subdomains in your Docker Compose configuration, you would still need to set up corresponding DNS records for those subdomains to be accessible over the internet.

#### Configuring DNS

To setup the DNS A records, you must use the dashboard provided by your service.

For instance, if you registered your domain with Namecheap, login there and open the dashboard to manage your domain like `my-domain.com` (under Advanced DNS) and add the subdomain portion only as an A record pointing to your server VM IP, e.g.:

- A record: host=`service-subdomain` (without `.my-domain.com`), value=your VM IP, TTL=automatic.

If you use your VM provider also as your registrar, e.g. with SSDNodes or similar services, you would use their dashboard or control panel to define A records. In SSDNodes you will find a DNS zone corresponding to the registered domain, and you will add A-records there. For example, if your server’s public IP address is 203.0.113.0, and you want to create a subdomain `service1.your-domain.com`, you would create an A record that points `service1.your-domain.com` to 203.0.113.0. This way, when someone visits `service1.your-domain.com`, their request is directed to your server at 203.0.113.0. Your NGINX reverse proxy then routes the request to the correct Docker service based on the `VIRTUAL_HOST` environment variable.

> Note that DNS takes time to propagate. You can use an online DNS propagation checker like <https://www.whatsmydns.net/> to check if the DNS has propagated worldwide. Once you see that DNS has propagated, just do `docker compose down` (add `-v` if you want to remove also volumes) and then `up` for your NGINX proxy script.

You can check your DNS propagation with `nslookup` in Ubuntu, e.g.:

```bash
nslookup YOURDOMAIN
nslookup cadmus-PRJ.YOURDOMAIN
nslookup cadmus-PRJ-api.YOURDOMAIN
nslookup cadmus-biblio-api.YOURDOMAIN
```

`nslookup` is part of the `dnsutils` package. You can install it using the following command:

```bash
sudo apt-get update
sudo apt-get install dnsutils
```

## (B) Alternative Method

To use HTTPS, you need to make some changes to the previous configuration to use a [certificate](https://en.wikipedia.org/wiki/Public_key_certificate) and change the URIs protocol from HTTP to HTTPS. Of course, there are several other methods, but the one illustrated here just continues the above configuration.

### Getting a Certificate

First you need a **certificate**. Get it from somewhere (e.g. <https://letsencrypt.org>), and prepare it in these formats:

- CER with KEY.
- PFX: you can convert a CER (or other format) certificate with its key file into a PFX file using the Linux `openssl` tool, like this:

```bash
openssl pkcs12 -export -out certificate.pfx -inkey <NAME>.key -in <NAME>.cer
```

Here your mileage may vary according to the format you get for the certificate. See the [openssl manual](https://www.openssl.org/docs/manmaster/man1/) for more, e.g. to convert PEM into CRT and KEY:

```bash
openssl x509 -outform der -in fullchain.pem -out docker_it.crt
openssl rsa -outform der -in privkey.pem -out docker_it.key
```

Then, place the 3 files under some folder in your host, e.g.:

- my CER and KEY files are under `opt/cadmus/cert`.
- my PFX file is under `opt/cadmus/nginx`.

This is required because we are going to share these certificates with the services running inside the Docker containers via a Docker volume. Using a volume is the suggested way of making a certificate available to what's inside a Docker image, without having to build an image with the certificate inside it, which would not be secure, nor practical.

### Passing Certificates to the API

- reference: [ASP.NET CORE SSL in Docker](https://docs.microsoft.com/en-us/aspnet/core/security/docker-compose-https).

The next step is passing our certificates to the API service inside the Cadmus Docker stack.

> As an ASP.NET API, the Cadmus API service uses [Kestrel](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel).

(1) in the API service of the Docker compose script add a **volume** to share the PFX certificate file:

```yml
volumes:
  - /opt/cadmus/cert/certificate.pfx:/app/Infrastructure/Certificate/certificate.pfx
```

This instruction means that the file `certificate.pfx` under folder `/opt/cadmus/cert` in our host machine will be shared via a Docker volume pointing to file `/app/Infrastructure/Certificate/certificate.pfx` in the Docker image file system. This location is where Kestrel (the web server used by Cadmus API) will be instructed to find the certificate.

(2) continuing in the Docker compose script, add these environment variables in the same API service section of the Docker script, to tell Kestrel about the certificate:

```yml
environment:
  - ASPNETCORE_URLS=https://+:443;http://+:80
  - ASPNETCORE_Kestrel__Certificates__Default__Path=/app/Infrastructure/Certificate/certificate.pfx
  - ASPNETCORE_Kestrel__Certificates__Default__Password=YOURCERTPASSWORD
```

Of course, replace `YOURCERTPASSWORD` with the password used for your certificate.

These variables tell Kestrel that the HTTPS port is 443, the HTTP port is 80, the certificate is found at the specified path, and its password is that specified.

As here there is no proxy, the API itself must redirect HTTP to HTTPS and add the HSTS header, so also add:

```yml
environment:
  - SERVER__USEHSTS=true
  - SERVER__USEHTTPSREDIRECTION=true
  - SERVER__HTTPSPORT=443
```

> 💥 Mind the number of underscore (`_`) characters in these variable names! Please note that `ASPNETCORE_` ends with 1 underscore, whereas all the other underscores in the variable name come with 2 of them.

(3) still in this `environment` section, be sure to add an HTTPS (rather than HTTP) allowed origin for CORS, e.g.:

```yml
- ALLOWEDORIGINS__0=https://docker.somewhere.it
```

> The suffix `__0` here is just the index in the array of allowed origins. So here it happens to be `0`, because it's the first origin I put in my list. Should you have more entries, change this index accordingly, remembering that it's 0-based (so the first origin you add is `ALLOWEDORIGINS__0`, the second `ALLOWEDORIGINS__1`, etc.).

This is enough for the API service: all what we did was sharing our PFX certificate file with Kestrel running in the Docker container, and telling it where to find this certificate.

Also, given that our frontend web app will be served in HTTPS, we ensured that its URI is among the allowed origins for this API.

### Passing Certificates to the Frontend

The frontend app uses [NGINX](https://www.nginx.com/) to serve the web app. You can find the default NGINX configuration for it among the source files of the Cadmus web app, in its GitHub repository.

(1) rather than modifying this configuration and rebuild the image, we're going to replace it with a new one, using our CER and KEY certificates. In the new NGINX configuration, the `server` section is replaced with this one:

```nginx
server {
  listen 443 ssl;
  listen 80;
  server_name localhost;
  ssl_certificate docker_it.cer;
  ssl_certificate_key docker_it.key;

  gzip on;
  gzip_min_length 1000;
  gzip_proxied expired no-cache no-store private auth;
  gzip_types text/plain text/css application/json application/javascript application/x-javascript text/xml application/xml application/xml+rss text/javascript;

  location / {
    root /usr/share/nginx/html;
    index index.html index.htm;
    try_files $uri $uri/ /index.html;
  }

  error_page 500 502 503 504 /50x.html;
  location = /50x.html {
    root /usr/share/nginx/html;
  }
}
```

The relevant changes are:

- `listen 443 ssl` for HTTPS.
- the `ssl_certificate` lines to define the CER and KEY certificates to be used.

The rest of the section is unchanged (including the security headers, if your app `nginx.conf` has them: see [frontend headers](security#frontend-headers)). In this case you should also add HTTP to HTTPS redirection and HSTS, as there is no proxy to do it. Save this new `nginx.conf` configuration file somewhere in your host, e.g. in `/opt/cadmus/nginx`.

(2) in the Docker compose script, head to the `cadmus-app` service section, and make these changes:

- ensure you have changed the image name to reference your production version for the app. The default image name in the GitHub source refers to the development version, which targets API in localhost. Your production version should change the `env.js` file so that API are located at their HTTPS URIs.
- ensure that both ports 80 and 443 are exposed.
- add volumes to pass the NGINX configuration and the CER and KEY files to the Docker container.

Here is a sample:

```yml
cadmus-app:
  restart: always
  image: vedph2020/cadmus-app:0.0.10-prod
  ports:
    - 80:80
    - 443:443
  depends_on:
    - cadmus-api
    - cadmus-db
  networks:
    - cadmus-network
  volumes:
    # https://www.techrepublic.com/article/how-to-enable-ssl-on-nginx/
    # overwrite nginx.conf to use SSL with certificates from the host
    - /opt/cadmus/nginx/nginx.conf:/etc/nginx/nginx.conf
    - /opt/cadmus/nginx/docker_it.cer:/etc/nginx/docker_it.cer
    - /opt/cadmus/nginx/docker_it.key:/etc/nginx/docker_it.key
```

## (C) Using Your Certificate

### C1 - Proxy

The proxy service is provided by NGINX Proxy Companion. The only relevant difference from the [above configuration](#a-nginx-proxy-companion) is that here _we already have a certificate_ to use, represented by these two files (where `YOURDOMAIN` is your domain name, e.g. `febo.disputedborders.unitn.it`):

- `YOURDOMAIN.crt`
- `YOURDOMAIN.key`

The setup procedure is thus a variation of the standard one:

▶️ 1. create a Docker network: `docker network create nginx-proxy`

▶️ 2. create a `dockers/proxy` folder.

▶️ 3. place in this folder:

- the 2 certificate files (`crt` and `key`).
- a `docker-compose.yml` for the reverse proxy service, with this content:

```yml
services:
  nginx-proxy:
    image: nginxproxy/nginx-proxy
    restart: unless-stopped
    container_name: nginx-proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/tmp/docker.sock:ro
      - ./certs:/etc/nginx/certs:ro
      - vhost:/etc/nginx/vhost.d
      - html:/usr/share/nginx/html
    environment:
      - ENABLE_IPV6=true
      # add these to help with debugging
      #- DEBUG=true
      #- NGINX_PROXY_DEBUG=true
    networks:
      - nginx-proxy

networks:
  nginx-proxy:
    external: true

volumes:
  #ssl-cert-volume:
  vhost:
  html:
```

This uses a volume to store the certificate files.

▶️ 4. create a certificates directory and place the files there with their symbolic links for the API subdomain:

```sh
cd dockers/proxy
mkdir certs
cp *.crt certs/
cp *.key certs/
cd certs
ln -s YOURDOMAIN.crt api.YOURDOMAIN.crt
ln -s YOURDOMAIN.key api.YOURDOMAIN.key
chmod 644 *.crt
chmod 600 *.key
```

> The names of the certificate files must match the `VIRTUAL_HOST` values used in docker compose, which usually are equal to the domain name. Here we have a `VIRTUAL_HOST` equal to the domain name, and another one for the API equal to the subdomain name; that's why we create links here. This way, when `nginx-proxy` looks for certificates matching either `VIRTUAL_HOST` value (`YOURDOMAIN` or `api.YOURDOMAIN`), it will find the appropriate certificate files.

At this stage, we can't start the proxy yet because we first need to start the Cadmus services it must deal with.

### C2 - Cadmus

▶️ 1. create a `dockers/cadmus-PRJ` folder (replace `PRJ` with your project name).

▶️ 2. place in this folder a `docker-compose.yml` file with this content (I replaced sensitive data with `...OMITTED...`):

```yml
services:
  # MongoDB
  cadmus-PRJ-mongo:
    image: mongo
    restart: unless-stopped
    container_name: cadmus-PRJ-mongo
    environment:
      - MONGO_DATA_DIR=/data/db
      - MONGO_LOG_DIR=/dev/null
    command: mongod --logpath=/dev/null
    ports:
      # local access only (e.g. for backups)
      - 127.0.0.1:27017:27017
    volumes:
      - mongo-vol:/data/db
    networks:
      - nginx-proxy

  # PostgreSQL
  cadmus-PRJ-pgsql:
    image: postgres
    restart: unless-stopped
    container_name: cadmus-PRJ-pgsql
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=postgres
    ports:
      # local access only (e.g. for backups)
      - 127.0.0.1:5432:5432
    volumes:
      - pgsql-vol:/var/lib/postgresql/data
    networks:
      - nginx-proxy

  # Cadmus PRJ API
  cadmus-PRJ-api:
    image: vedph2020/cadmus-PRJ-api:1.0.3
    restart: unless-stopped
    container_name: cadmus-PRJ-api
    # optional (the proxy uses the Docker network): local access only
    ports:
      - 127.0.0.1:5105:8080
    depends_on:
      - cadmus-PRJ-mongo
      - cadmus-PRJ-pgsql
    environment:
      - VIRTUAL_HOST=api.YOURDOMAIN
      # 8080, not 5105!
      - VIRTUAL_PORT=8080
      - ASPNETCORE_URLS=http://+:8080
      - CONNECTIONSTRINGS__DEFAULT=mongodb://cadmus-PRJ-mongo:27017/{0}
      - CONNECTIONSTRINGS__AUTH=Server=cadmus-PRJ-pgsql;port=5432;Database={0};User Id=postgres;Password=postgres;Include Error Detail=True
      - CONNECTIONSTRINGS__INDEX=Server=cadmus-PRJ-pgsql;port=5432;Database={0};User Id=postgres;Password=postgres;Include Error Detail=True
      - STOCKUSERS__0__PASSWORD=...OMITTED...
      - ALLOWEDORIGINS__0=https://YOURDOMAIN
      - JWT__SECUREKEY=...OMITTED...
      - SEED__DELAY=20
      - MESSAGING__APIROOTURL=https://api.YOURDOMAIN
      - MESSAGING__APPROOTURL=https://YOURDOMAIN
      #- MESSAGING__SUPPORTEMAIL=...
    networks:
      - nginx-proxy

  # Cadmus PRJ App
  cadmus-app:
    image: vedph2020/cadmus-PRJ-app:4.0.0
    restart: unless-stopped
    container_name: cadmus-PRJ-app
    # optional (the proxy uses the Docker network): local access only
    ports:
      - 127.0.0.1:4200:80
    depends_on:
      - cadmus-PRJ-api
    environment:
      - VIRTUAL_HOST=YOURDOMAIN
      # 80, not 4200!
      - VIRTUAL_PORT=80
    volumes:
      - /opt/cadmus-PRJ/env.js:/usr/share/nginx/html/env.js
    networks:
      - nginx-proxy

volumes:
  mongo-vol:
  pgsql-vol:

networks:
  nginx-proxy:
    external: true
```

> Note that within the Docker network, `nginx-proxy` should connect to the container's **internal** port (80), not the host-mapped port (4200). The host port mapping (4200:80) is only relevant for connections from _outside_ Docker; it is bound to `127.0.0.1` so that the services cannot be reached from the Internet bypassing the proxy (Docker published ports bypass the host firewall).

💡 This setup will expose port 80 (and 443 for SSL) to the outside world, and automatically route traffic to the correct service based on the domain name used to access your server. The `jwilder/nginx-proxy` image uses Docker labels to determine which service a request should be routed to, so we need to add a `VIRTUAL_HOST` environment variable to each of the exposed services with its domain name for that service.

▶️ 3. create file `/opt/cadmus-PRJ/env.js` with this content (of course adjust the version number and use your domain name):

```js
(function (window) {
  window.__env = window.__env || {};
  window.__env.apiUrl = "https://api.YOURDOMAIN/api/";
  window.__env.version = "1.0.0";
  window.__env.thesImportEnabled = true;
})(this);
```

💡 This will be used by the bound volume in the above Docker compose script to provide host-specific parameters to the web app. While most of the host-specific parameters are provided to the backend API via environment variables, this can't be done for a JS app, which has no way to access them. So, having them in an external file bound to the containerized app allows us to change the settings without touching the app's Docker image nor its container.

▶️ 4. start the Cadmus services:

```sh
cd dockers/cadmus-PRJ
sudo docker compose up
```

> I omit `-d` to see the log while services start thus being able to check if everything works as expected.

### C3. Start Proxy

Once Cadmus service are up and running, start the proxy service:

```sh
cd dockers/proxy
sudo docker compose up -d
```

👉 To check if the app is running:

```sh
docker exec cadmus-PRJ-app netstat -tulpn
```

👉 To ensure that from the nginx-proxy container, we can reach the app container via the Docker network:

```sh
docker exec nginx-proxy curl -sI http://cadmus-PRJ-app
```

👉 To read the internal NGINX proxy configuration:

```sh
docker exec nginx-proxy cat /etc/nginx/conf.d/default.conf
```

> 💡 Reading this configuration is one of the first steps you should take when dealing with HTTPS issues, because it contains useful comments by the NGINX proxy service which generated it.

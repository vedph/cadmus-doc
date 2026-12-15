---
title: "Security"
layout: default
parent: "Deployment"
nav_order: 4
---

# Security

- [Security](#security)
  - [Overview](#overview)
  - [Checklist](#checklist)
  - [HTTPS, Redirection and HSTS](#https-redirection-and-hsts)
    - [Reverse Proxy](#reverse-proxy)
    - [API Server Settings](#api-server-settings)
  - [Forwarded Headers](#forwarded-headers)
  - [Security Headers](#security-headers)
    - [API Headers](#api-headers)
    - [Frontend Headers](#frontend-headers)
    - [Proxy Headers](#proxy-headers)
    - [Content Security Policy for the Frontend](#content-security-policy-for-the-frontend)
  - [CORS](#cors)
  - [Authentication and Secrets](#authentication-and-secrets)
  - [Lookup Proxy](#lookup-proxy)
  - [Rate Limiting](#rate-limiting)
  - [Information Disclosure](#information-disclosure)
  - [Databases and Network Exposure](#databases-and-network-exposure)
  - [Keeping Software Updated](#keeping-software-updated)
  - [Privacy: Third-Party Resources](#privacy-third-party-resources)
    - [Self-Hosting Fonts](#self-hosting-fonts)
  - [Answering Security Scans](#answering-security-scans)
  - [For API Developers](#for-api-developers)

This page explains how to securely deploy a Cadmus stack, and how to configure each of its security-related features. All the API settings mentioned here are shared by `Cadmus.Api` and by every API built on it (they come from the `Cadmus.Api.Security` and `Cadmus.Api.Config` libraries), so they apply to any Cadmus project.

As for any other API setting, you can set them in `appsettings.json` or, more commonly, via environment variables in your `docker-compose.yml` script, where a `:` in a setting path becomes `__`, and array items are numbered (e.g. `ForwardedHeaders:KnownNetworks[0]` becomes `FORWARDEDHEADERS__KNOWNNETWORKS__0`). See [settings and environment variables](app#settings-and-environment-variables).

## Overview

A typical Cadmus deployment has 3 layers, each with its own security duties:

```mermaid
flowchart LR
  browser["browser"] -- HTTPS --> proxy["reverse proxy<br/>(e.g. nginx-proxy)"]
  proxy -- HTTP --> app["app container<br/>(NGINX + Angular)"]
  proxy -- HTTP --> api["API container<br/>(ASP.NET Kestrel)"]
  api --> db[("MongoDB<br/>PostgreSQL")]
```

1. the **reverse proxy** is the only service exposed to the Internet. It terminates HTTPS (it owns the certificate), redirects HTTP to HTTPS, and is the best place for policies which depend on your domain names, like HSTS and a full content security policy.
2. the **frontend app container** serves the static Angular files via NGINX. Its HTML page is what users load in their browser, so most browser security headers (framing, content security policy, permissions) matter here.
3. the **API container** serves JSON data to the frontend. It enforces authentication, authorization, CORS and rate limiting, and adds its own security headers to all its responses.

The browser loads the app from its domain (e.g. `https://cadmus-prj.mydomain.org`), and then calls the API directly at the URL set in the app `env.js` (e.g. `https://api.cadmus-prj.mydomain.org/api/`), so both go through the reverse proxy.

Here is a summary of which layer handles what:

| concern                                  | reverse proxy             | app container               | API                                      |
| ---------------------------------------- | ------------------------- | --------------------------- | ---------------------------------------- |
| HTTPS (certificate)                      | ✅                         | -                           | -                                        |
| HTTP to HTTPS redirection                | ✅                         | -                           | optional (`Server:UseHttpsRedirection`)  |
| HSTS                                     | ✅ (recommended)           | -                           | optional (`Server:UseHSTS`)              |
| `X-Frame-Options`, CSP `frame-ancestors` | optional                  | ✅ (from app image)          | ✅                                        |
| full content security policy            | ✅ (domain-specific)       | -                           | ✅ (API responses)                        |
| other security headers                   | optional                  | ✅ (from app image)          | ✅                                        |
| client IP and scheme                     | sets `X-Forwarded-*`      | -                           | trusts them from known proxies           |
| CORS, authentication, rate limiting      | -                         | -                           | ✅                                        |
| version disclosure                       | `server_tokens off`       | `server_tokens off`         | no `Server` header                       |

> ⚠️ The app container security headers are defined in the `nginx.conf` file of the frontend image. They are included in the Cadmus shell template since December 2026: older apps must be updated as explained [below](#frontend-headers).

## Checklist

Before going live, check that:

1. ✅ only the reverse proxy ports (80 and 443) are reachable from the Internet. All the other published ports (API, app, databases) are bound to `127.0.0.1` (e.g. `127.0.0.1:5080:8080`), or not published at all ([details](#databases-and-network-exposure)).
2. ✅ HTTP is redirected to HTTPS, and HSTS is enabled, by the reverse proxy ([details](#https-redirection-and-hsts)).
3. ✅ `ALLOWEDORIGINS__0` (and any other origin) is the HTTPS URL of your frontend app, with no `localhost` or `http://` origins left ([details](#cors)).
4. ✅ `JWT__SECUREKEY` is a new random key, and all the stock users passwords (`STOCKUSERS__0__PASSWORD`, etc.) are changed ([details](#authentication-and-secrets)).
5. ✅ the database passwords are not the default ones, if the databases are reachable by anyone else than the API ([details](#databases-and-network-exposure)).
6. ✅ the API trusts the forwarded headers from your proxy: look at the `Forwarded headers: ...` line in its log ([details](#forwarded-headers)).
7. ✅ all the images are up to date, including the reverse proxy ([details](#keeping-software-updated)).
8. ✅ the frontend image includes the security headers, and does not load third-party resources (like Google Fonts) without consent where privacy regulations require it ([details](#privacy-third-party-resources)).

To check the result, you can use online scanners like [Mozilla Observatory](https://developer.mozilla.org/en-US/observatory) or [securityheaders.com](https://securityheaders.com) for both the app and the API URLs, or just look at the response headers with:

```sh
curl -s -D - -o /dev/null https://cadmus-prj.mydomain.org
# any API endpoint: this one requires authentication, so it returns 401,
# but its response has all the security headers
curl -s -D - -o /dev/null https://api.cadmus-prj.mydomain.org/api/thesauri
```

## HTTPS, Redirection and HSTS

### Reverse Proxy

HTTPS should be provided by a reverse proxy, as explained in [configuring HTTPS](https). The containerized services then use plain HTTP inside the Docker network.

When using [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) with its ACME companion:

- **HTTP to HTTPS redirection** is enabled by default for every virtual host having a certificate (`HTTPS_METHOD=redirect`). Do not set `HTTPS_METHOD=noredirect` in production.
- **HSTS** (`Strict-Transport-Security`) is added by default with `max-age=31536000` (1 year). You can change it with the `HSTS` environment variable of each proxied service, e.g. `HSTS=max-age=31536000; includeSubDomains`. Use `includeSubDomains` only when _all_ the subdomains of your domain support HTTPS; and add `preload` only if you want to submit your domain to the browsers [preload list](https://hstspreload.org), which is hard to revert.

When the reverse proxy is managed by someone else (e.g. your institution IT department), ask them to enable the redirection and HSTS with a `max-age` of at least 1 year (31536000 seconds). A short `max-age` like `86400` (1 day) is flagged by most security scanners.

### API Server Settings

The API can also add HSTS and redirect HTTP to HTTPS by itself. This is disabled by default, because usually both are done by the proxy; you might want to enable HSTS in the API too, e.g. when you do not control the proxy configuration.

| setting                        | environment variable                  | default | description                                                                                                                                   |
| ------------------------------ | ------------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `Server:UseHSTS`               | `SERVER__USEHSTS`                     | `false` | true to add the `Strict-Transport-Security` header to HTTPS responses (never in the `Development` environment).                                |
| `Server:HstsMaxAgeDays`        | `SERVER__HSTSMAXAGEDAYS`              | `365`   | the HSTS max age in days.                                                                                                                     |
| `Server:HstsIncludeSubDomains` | `SERVER__HSTSINCLUDESUBDOMAINS`       | `false` | true to add `includeSubDomains` to HSTS.                                                                                                      |
| `Server:HstsPreload`           | `SERVER__HSTSPRELOAD`                 | `false` | true to add `preload` to HSTS.                                                                                                                |
| `Server:UseHttpsRedirection`   | `SERVER__USEHTTPSREDIRECTION`         | `false` | true to redirect HTTP requests to HTTPS.                                                                                                      |
| `Server:HttpsPort`             | `SERVER__HTTPSPORT`                   |         | the public HTTPS port to redirect to (e.g. `443`). Required for redirection behind a proxy, as the container itself does not listen to HTTPS. |

💡 Remember that:

- HSTS is sent only in responses to HTTPS requests, and never for `localhost`. Behind a proxy, the container receives HTTP requests: the API knows that the original request was HTTPS only from the `X-Forwarded-Proto` header added by the proxy, which is trusted only when the [forwarded headers](#forwarded-headers) are correctly configured.
- for an API, redirection is just a fallback: a client which sent a token via plain HTTP has already disclosed it. What really protects users is that the app calls the API with an `https://` URL (in `env.js`), and HSTS.
- if instead you configure HTTPS directly in the API container, without a proxy (see [passing certificates to the API](https#passing-certificates-to-the-api)), set both `SERVER__USEHSTS` and `SERVER__USEHTTPSREDIRECTION` to `true`.

## Forwarded Headers

Behind a reverse proxy, the API receives all the requests from the proxy, so it would see the proxy IP address and the `http` scheme rather than those of the client. The proxy adds the original values to the `X-Forwarded-For` (client IP address) and `X-Forwarded-Proto` (scheme) headers, but the API must trust these headers only when they come from the proxy; otherwise, anyone could fake them, e.g. to evade the rate limit.

The client IP address is used by the [rate limiter](#rate-limiting) and in the log; the scheme is used for HSTS, HTTPS redirection, and the URLs of the OpenAPI document (so that the Scalar page calls the API via HTTPS).

| setting                            | environment variable                 | default          | description                                                                                                                                                     |
| ---------------------------------- | ------------------------------------ | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ForwardedHeaders:KnownNetworks`   | `FORWARDEDHEADERS__KNOWNNETWORKS__0` | private networks | the networks (CIDR, e.g. `172.30.0.0/16`) of the trusted reverse proxies.                                                                                       |
| `ForwardedHeaders:KnownProxies`    | `FORWARDEDHEADERS__KNOWNPROXIES__0`  |                  | the IP addresses of the trusted reverse proxies.                                                                                                                |
| `ForwardedHeaders:TrustAllProxies` | `FORWARDEDHEADERS__TRUSTALLPROXIES`  | `false`          | true to trust the forwarded headers from any sender. Use only if the API port is reachable exclusively via the proxy, otherwise clients can fake their address. |
| `ForwardedHeaders:ForwardLimit`    | `FORWARDEDHEADERS__FORWARDLIMIT`     | `1`              | the number of proxies in front of the API (e.g. 2 for a CDN in front of NGINX).                                                                                 |

Localhost is always trusted. When the `ForwardedHeaders` section is not configured at all, the API trusts the private networks (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`), which covers a dockerized proxy on any Docker network. This works out of the box with the setup described in [configuring HTTPS](https). Setting any of the `ForwardedHeaders` variables replaces this default, so you can restrict trust to your proxy network only, e.g.:

```yml
environment:
  - FORWARDEDHEADERS__KNOWNNETWORKS__0=172.30.0.0/16
```

Trusting a whole network is safe as long as only your own containers are connected to it, and as long as the API port is not reachable from the outside (see [network exposure](#databases-and-network-exposure)). With a proxy installed in the host rather than in Docker, requests reach the container from the Docker network gateway, which is in `172.16.0.0/12`, so the default works too.

The proxy must set the headers: nginx-proxy does it by default; Apache `mod_proxy` sets `X-Forwarded-For` automatically; in a custom NGINX configuration add:

```nginx
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```

At startup the API logs a line like `Forwarded headers: trusted proxies=::1, networks=127.0.0.0/8, 10.0.0.0/8, ...` which shows what it trusts.

⚠️ Do not set `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true`: this adds another forwarded headers middleware, which trusts any sender and bypasses this configuration.

## Security Headers

Security headers instruct browsers to restrict what a page can do, e.g. preventing other sites from embedding it in a frame (clickjacking), guessing content types, or using device features.

### API Headers

The API adds these headers to all its responses, including errors:

| header                              | default value                                                                    | purpose                                                               |
| ----------------------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `X-Content-Type-Options`            | `nosniff`                                                                        | never guess content types.                                            |
| `X-Frame-Options`                   | `DENY`                                                                           | never allow framing (older browsers).                                 |
| `Content-Security-Policy`           | `default-src 'none'; frame-ancestors 'none'; base-uri 'none'; form-action 'none'` | API responses are data: they load nothing and cannot be framed.       |
| `Referrer-Policy`                   | `no-referrer`                                                                    | do not leak URLs.                                                     |
| `Permissions-Policy`                | all features disabled (`camera=()`, `geolocation=()`, etc.)                      | no device features.                                                   |
| `X-Permitted-Cross-Domain-Policies` | `none`                                                                           | no Flash/PDF cross-domain policies.                                   |
| `Cross-Origin-Opener-Policy`        | `same-origin`                                                                    | isolate browsing context.                                             |
| `Cache-Control`                     | `no-store`                                                                       | do not store API data in caches (only for responses not setting it). |

The API documentation pages (Scalar under `/scalar`, and the OpenAPI document under `/openapi`) are HTML pages loading scripts and styles, so they get a different content security policy, which only prevents framing and plugins: `frame-ancestors 'none'; object-src 'none'; base-uri 'self'`.

Any header added by an endpoint (e.g. a caching policy) takes precedence. You can change each header value, or omit it by setting it to an empty value, via these settings in the `SecurityHeaders` section:

| setting                      | environment variable                            |
| ---------------------------- | ----------------------------------------------- |
| `IsDisabled`                 | `SECURITYHEADERS__ISDISABLED`                   |
| `ContentTypeOptions`         | `SECURITYHEADERS__CONTENTTYPEOPTIONS`           |
| `FrameOptions`               | `SECURITYHEADERS__FRAMEOPTIONS`                 |
| `ContentSecurityPolicy`      | `SECURITYHEADERS__CONTENTSECURITYPOLICY`        |
| `DocsContentSecurityPolicy`  | `SECURITYHEADERS__DOCSCONTENTSECURITYPOLICY`    |
| `DocsPaths`                  | `SECURITYHEADERS__DOCSPATHS__0`, ...            |
| `ReferrerPolicy`             | `SECURITYHEADERS__REFERRERPOLICY`               |
| `PermissionsPolicy`          | `SECURITYHEADERS__PERMISSIONSPOLICY`            |
| `PermittedCrossDomainPolicies` | `SECURITYHEADERS__PERMITTEDCROSSDOMAINPOLICIES` |
| `CrossOriginOpenerPolicy`    | `SECURITYHEADERS__CROSSORIGINOPENERPOLICY`      |
| `CacheControl`               | `SECURITYHEADERS__CACHECONTROL`                 |

For instance, to omit the `Cache-Control` header:

```yml
environment:
  - SECURITYHEADERS__CACHECONTROL=
```

Set `SECURITYHEADERS__ISDISABLED=true` only if all these headers are added by your reverse proxy for the API host.

### Frontend Headers

The frontend app is served by NGINX in its container, configured by the `nginx.conf` file in the app repository (copied into the image by its `Dockerfile`). Since December 2026 the Cadmus shell template includes these directives in it:

```nginx
http {
  # ...
  sendfile on;

  # do not disclose the NGINX version
  server_tokens off;

  # ...
  server {
    listen 80;
    listen [::]:80;
    server_name localhost;

    # security headers
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header Content-Security-Policy "frame-ancestors 'self'; object-src 'none'; base-uri 'self'" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=(), payment=(), usb=(), midi=(), magnetometer=(), gyroscope=(), accelerometer=()" always;
    add_header X-Permitted-Cross-Domain-Policies "none" always;

    # ... (gzip and location blocks unchanged)
  }
}
```

▶️ For an existing app, copy these lines into its `nginx.conf` and rebuild its image. Alternatively, without rebuilding, save the modified `nginx.conf` in the host and bind it into the container, replacing the one in the image:

```yml
cadmus-__PRJ__-app:
  # ...
  volumes:
    - ./env.js:/usr/share/nginx/html/env.js
    - ./nginx.conf:/etc/nginx/nginx.conf:ro
```

💡 Notes:

- `always` adds the headers also to error responses.
- NGINX `add_header` directives are inherited by `location` blocks only if these do not define any `add_header` of their own. If you add a header in a location (e.g. a `Cache-Control` for `index.html`), repeat all the security headers there too.
- the content security policy here only restricts framing, plugins and the base URL, because it cannot break the app. A full policy restricting scripts and connections depends on the URLs of your API and lookup services, so it is better defined in the reverse proxy: see [below](#content-security-policy-for-the-frontend).
- framing is allowed only from the app itself (`SAMEORIGIN`, `'self'`). If your app must be embedded by another site, replace them with `frame-ancestors 'self' https://othersite.org` and remove `X-Frame-Options`.

### Proxy Headers

You can also add headers in the reverse proxy, e.g. when you cannot rebuild the app image, or to add a full content security policy.

With nginx-proxy, place a file named after the `VIRTUAL_HOST` of the service in the proxy `/etc/nginx/vhost.d` folder: its content is included in the `server` block generated for that host. To edit these files easily, bind that folder to the host rather than using a named volume, in both the proxy and the ACME companion services:

```yml
services:
  nginx-proxy:
    # ...
    volumes:
      - ./vhost.d:/etc/nginx/vhost.d
      # ...
  acme-companion:
    # ...
    volumes:
      - ./vhost.d:/etc/nginx/vhost.d
      # ...
```

Then create e.g. `vhost.d/cadmus-prj.mydomain.org` with the desired directives:

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header Content-Security-Policy "frame-ancestors 'self'; object-src 'none'; base-uri 'self'" always;
```

and reload the proxy with `docker exec nginx-proxy nginx -s reload`. Also add `server_tokens off;` to a file in the proxy `/etc/nginx/conf.d` folder (e.g. `conf.d/tokens.conf`) to hide its version.

⚠️ **Avoid duplicate headers**: when both the proxy and a container add the same header, browsers receive it twice. For `Content-Security-Policy` this is harmless, as all the policies are enforced (so the result is the most restrictive combination); but for headers like `X-Frame-Options` two values (`DENY, SAMEORIGIN`) are invalid and ignored. So, if your proxy already adds a header, either remove it from the container, or ensure the proxy replaces it (e.g. in NGINX with `proxy_hide_header X-Frame-Options;` before its `add_header`).

### Content Security Policy for the Frontend

A full content security policy (CSP) is the most effective protection against cross-site scripting: it tells the browser which origins scripts, styles, fonts, images and connections can come from. As the Cadmus app keeps the user token in the browser, this is an important hardening measure; but it must list all the external services used by your app (the API, the bibliography API, lookup services like VIAF or GeoNames, map tiles, etc.), so it depends on each deployment.

A starting point for the app host is:

```txt
default-src 'self';
script-src 'self' 'unsafe-inline';
style-src 'self' 'unsafe-inline';
font-src 'self' data:;
img-src 'self' data: blob: https:;
worker-src 'self' blob:;
connect-src 'self' https://api.cadmus-prj.mydomain.org https://biblio-api.mydomain.org;
frame-ancestors 'self';
object-src 'none';
base-uri 'self';
form-action 'self'
```

(written in a single line in the header). `'unsafe-inline'` is required by the inline script in the app `index.html` and by Angular styles. Add to `connect-src` (or to `img-src`, `font-src`) all the other services your app uses, and `https://fonts.googleapis.com` to `style-src` and `https://fonts.gstatic.com` to `font-src` if you still load Google Fonts.

▶️ Always start with the `Content-Security-Policy-Report-Only` header rather than `Content-Security-Policy`: this way the browser only reports violations in its console, without blocking anything. Use all the app features (including lookups, maps, previews and code editors), fix the policy until no violation is reported, and only then switch to `Content-Security-Policy`.

## CORS

The API accepts cross-origin requests (i.e. from the frontend app, which has a different origin) only from the origins listed in `AllowedOrigins`:

```yml
environment:
  - ALLOWEDORIGINS__0=https://cadmus-prj.mydomain.org
```

- list only the HTTPS URLs of your apps, without paths. Trailing slashes are ignored (`https://cadmus-prj.mydomain.org/` is the same as `https://cadmus-prj.mydomain.org`).
- in production remove `http://localhost:4200` and any `http://` origin, which are used only for development and testing.
- `*` allows any origin, but without credentials. Never use it for an editor API.
- at startup, the API logs the effective origins in a `CORS allowed origins: ...` line.

## Authentication and Secrets

The API uses JWT tokens signed with the key in `Jwt:SecureKey`. Anyone knowing this key can forge tokens for any user, so:

▶️ set a new random key for each deployment, at least 32 characters long (the API refuses to start otherwise). Longer is better: you can generate one with:

```sh
openssl rand -base64 48
```

▶️ never use the key found in the source code or in the Docker image, nor reuse it among projects.

▶️ change the passwords of all the [stock users](app#stockusers), which are seeded with the database.

Other JWT settings are `Jwt:Issuer` and `Jwt:Audience` (`JWT__ISSUER`, `JWT__AUDIENCE`), and `Jwt:ExpirationMinutes` (`JWT__EXPIRATIONMINUTES`, default 180). Tokens cannot be revoked before they expire, so keep the expiration reasonably short. See the [Fusi.Api.Auth documentation](https://github.com/Myrmex/fusi-api-auth) for more.

💡 Secrets in the compose script: rather than writing secrets directly in `docker-compose.yml`, you can place them in a `.env` file in the same folder (readable only by the administrator, e.g. `chmod 600 .env`), and refer to them with variables:

```yml
environment:
  - JWT__SECUREKEY=${JWT_KEY}
  - STOCKUSERS__0__PASSWORD=${ADMIN_PASSWORD}
```

At startup the API logs all its environment variables, to help diagnosing configuration issues; secrets (passwords, keys, tokens, and passwords in connection strings) are masked with `***` in this log.

## Lookup Proxy

Some lookup services used by the editor (e.g. DBpedia) do not allow cross-origin requests from browsers. For them, the API provides a proxy endpoint (`GET api/proxy?uri=...`), which gets the specified URI on behalf of the browser.

As a proxy could be abused to make the server access anything, this endpoint:

- is available only to **authenticated** users (except for the public Cadmus bricks API).
- accepts only `http` and `https` URIs, without credentials.
- **refuses private, loopback and link-local destinations** (e.g. the databases in your Docker network, `localhost`, or cloud metadata endpoints like `169.254.169.254`). This is checked on the address actually connected to, so it cannot be evaded with DNS names or redirects.
- never forwards the user token, cookies or other credentials to the target, nor returns the target cookies.
- returns only data (JSON, XML, RDF, CSV, plain text): any other content, like HTML, is returned as plain text.
- limits time and size of responses, and returns generic error messages.

You can tune it with the `Proxy` section:

| setting                         | environment variable                    | default           | description                                                                                                                                                                          |
| ------------------------------- | --------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Proxy:AllowedHosts`            | `PROXY__ALLOWEDHOSTS__0`, ...           | any public host   | the only hosts the proxy can access: either exact names (`lookup.dbpedia.org`) or wildcards for subdomains (`*.dbpedia.org`). Recommended, if you know which services your app uses. |
| `Proxy:AllowPrivateNetworks`    | `PROXY__ALLOWPRIVATENETWORKS`           | `false`           | true to allow private network destinations: use only when a lookup service runs in your network, and then also restrict `AllowedHosts`.                                             |
| `Proxy:ForwardedRequestHeaders` | `PROXY__FORWARDEDREQUESTHEADERS__0`, ... | `Accept-Language` | the client headers forwarded to the target. Credentials are never forwarded.                                                                                                         |
| `Proxy:TimeoutSeconds`          | `PROXY__TIMEOUTSECONDS`                 | `30`              | request timeout.                                                                                                                                                                     |
| `Proxy:MaxResponseBytes`        | `PROXY__MAXRESPONSEBYTES`               | `10485760`        | maximum response size (10 MB).                                                                                                                                                       |
| `Proxy:MaxRedirects`            | `PROXY__MAXREDIRECTS`                   | `3`               | maximum number of redirects followed.                                                                                                                                                |

💡 Frontend note: the app adds the user token to all its HTTP requests, except for the URLs listed in its `AUTH_JWT_EXCLUDED_URLS` (in `app.config.ts`). So, when the app calls a third-party service directly (not via the proxy), it also sends the user token to it. App developers should add the URL prefixes of all the third-party services called directly to `AUTH_JWT_EXCLUDED_URLS`.

## Rate Limiting

The API can limit the number of requests each client can make in a time window, to mitigate abuse and denial of service attacks. This is disabled by default; if you enable it, carefully choose the parameters so that you don't cause unwanted denials to legitimate users (an editor session can make many requests).

| setting                 | environment variable     | default    | description                                                                                                                                                                                     |
| ----------------------- | ------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `RateLimit:IsDisabled`  | `RATELIMIT__ISDISABLED`  | `true`     | true to disable rate limiting; set it to `false` to enable it.                                                                                                                                  |
| `RateLimit:PermitLimit` | `RATELIMIT__PERMITLIMIT` | `100`      | the number of requests allowed to each client (the authenticated user name, or the IP address for anonymous requests) in the time window. Further requests get 429 with a `Retry-After` header. |
| `RateLimit:QueueLimit`  | `RATELIMIT__QUEUELIMIT`  | `0`        | the number of requests over the limit which are queued (rather than rejected) until the next time window.                                                                                       |
| `RateLimit:TimeWindow`  | `RATELIMIT__TIMEWINDOW`  | `00:01:00` | the rate limit time window, as `HH:MM:SS`.                                                                                                                                                      |

When the limit is exceeded and the mailer is enabled (`Mailer:IsEnabled`, `Mailer:Recipients`), a notification is sent to the recipients, at most once every 30 minutes.

⚠️ Anonymous clients are identified by their IP address, so the rate limiter works only when the API sees the real client address, which requires the [forwarded headers](#forwarded-headers) to be configured. Otherwise, all the anonymous users share the quota of the proxy address, and quickly hit the limit. To check it, set `SERILOG__MINIMUMLEVEL__DEFAULT=Debug` and look at the `Rate limit key: ...` lines in the API log while using the app from different machines: each anonymous user should have a different `ip:...` key.

For example:

```yml
environment:
  - RATELIMIT__ISDISABLED=false
  - RATELIMIT__PERMITLIMIT=300
  - RATELIMIT__TIMEWINDOW=00:01:00
```

## Information Disclosure

- the API does not send the `Server` header (which would disclose Kestrel), and in production its errors are generic (`500` with an RFC 9457 problem object without details); details are only in the API log.
- the frontend `nginx.conf` sets `server_tokens off`, so that NGINX does not disclose its version. Do the same in the reverse proxy.
- never run production containers with `ASPNETCORE_ENVIRONMENT=Development`: this enables the developer exception page, which shows error details.
- the API documentation (Scalar at `/scalar`, OpenAPI at `/openapi/v1.json`) is public: it describes the endpoints, but does not grant access to data, which is protected by authentication. If you prefer to hide it, block these paths in the reverse proxy.

## Databases and Network Exposure

- ⚠️ in Docker, a published port like `5432:5432` is reachable **from the Internet**, even when the host firewall (e.g. `ufw`) blocks it, because Docker bypasses it. Publish ports only when required, and always bind them to `127.0.0.1` (e.g. `127.0.0.1:5432:5432`), so that only the host can reach them (e.g. for backups). The proxy reaches the API and app containers via the Docker network, so their ports do not need to be published at all.
- the default MongoDB image has no authentication, and the default PostgreSQL password in the templates is `postgres`. This is acceptable only when the databases are not reachable by anyone else than the API in the Docker network. Otherwise, set strong passwords (`MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD`, `POSTGRES_PASSWORD`) and update the connection strings accordingly.
- admin UIs like `mongo-express` must never be exposed without authentication: bind their ports to `127.0.0.1` and access them via an SSH tunnel.
- see also [securing databases](app#securing-databases).

## Keeping Software Updated

Security scanners report the vulnerabilities of outdated software (e.g. an old NGINX version). Periodically:

- update the host OS (e.g. `sudo apt update && sudo apt upgrade`, or enable `unattended-upgrades` in Ubuntu).
- pull the latest images of the reverse proxy and of the databases, and recreate their containers:

  ```sh
  docker compose pull
  docker compose up -d
  ```

- use the latest version of the Cadmus API and app images. The app image is based on `nginx:alpine`, so rebuilding it (even without changes) picks the latest NGINX version.
- remove unused images with `docker image prune -a`.

## Privacy: Third-Party Resources

Some privacy regulations, like the European GDPR as interpreted by some courts (e.g. the German LG München I, 20.01.2022, 3 O 17493/20), consider loading resources from third parties (like Google Fonts) without the user consent a violation, because this discloses the user IP address to them. Security scanners report this as e.g. _Google resource included without consent_.

The Cadmus app template loads the Roboto font and the Material Icons from Google Fonts (`fonts.googleapis.com` and `fonts.gstatic.com`). To avoid this, self-host these fonts in the app.

### Self-Hosting Fonts

▶️ 1. add the fonts packages to the app:

```sh
pnpm add @fontsource/roboto material-icons
```

▶️ 2. remove the Google Fonts links from `src/index.html`:

```html
<link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500&display=swap" rel="stylesheet" />
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet" />
```

▶️ 3. import the fonts at the top of the global styles (`src/styles.scss`):

```scss
@use "@fontsource/roboto/300.css";
@use "@fontsource/roboto/400.css";
@use "@fontsource/roboto/500.css";
@use "material-icons/iconfont/material-icons.css";
```

(or add the same files to the `styles` array of `angular.json`). The fonts are then bundled with the app and served from its own origin. If your app uses other fonts or icon sets (e.g. Material Symbols via `material-symbols`), handle them in the same way.

▶️ 4. rebuild the app and check in the browser developer tools (network tab) that no request goes to `fonts.googleapis.com` or `fonts.gstatic.com`.

Other third-party services (like VIAF, DBpedia, GeoNames, or map tiles) are accessed only when users use the corresponding lookup features; mention them in your privacy policy.

## Answering Security Scans

Institutions often scan all the hosts in their domain, and report findings for the whole host. Here is how the typical findings map to the Cadmus stack:

| finding                                                                | where it is handled                                                                                                                          |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| no HTTPS, no redirection to HTTPS                                      | reverse proxy ([details](#reverse-proxy)).                                                                                                    |
| `Strict-Transport-Security` missing or with a short `max-age`         | reverse proxy (recommended), or API `Server:UseHSTS` ([details](#https-redirection-and-hsts)).                                                |
| `X-Frame-Options` missing, CSP without `frame-ancestors`               | app image `nginx.conf` ([details](#frontend-headers)); API: built in.                                                                        |
| `Content-Security-Policy` missing                                      | app image (minimal policy), reverse proxy (full policy, [details](#content-security-policy-for-the-frontend)); API: built in.                  |
| `Permissions-Policy`, `Referrer-Policy`, `X-Content-Type-Options`, `X-Permitted-Cross-Domain-Policies` missing | app image `nginx.conf`; API: built in.                                                                           |
| `Cache-Control` missing                                                | API: built in (`no-store`). For the app, static files use NGINX defaults (`ETag`, `Last-Modified`), which is fine.                            |
| NGINX version with known vulnerabilities                               | update the reverse proxy image and rebuild the app image ([details](#keeping-software-updated)); hide the version with `server_tokens off`.   |
| Google Fonts or other third-party resources without consent           | self-host fonts ([details](#self-hosting-fonts)).                                                                                             |
| cookies without `HttpOnly`/`SameSite`                                  | Cadmus does not use cookies (it uses tokens): such findings refer to other applications on the same host (e.g. `PHPSESSID` from PHP).         |
| PHP, jQuery without SRI, other fonts                                   | not used by Cadmus: they refer to other applications on the same host.                                                                       |
| no CDN, no redundant A records                                         | infrastructure choices, not related to the application.                                                                                     |

## For API Developers

Cadmus APIs configure all the security features in two calls from `Cadmus.Api.Config`, so that `Program.cs` remains minimal:

1. `ServiceConfigurator.ConfigureServices(builder.Services, config, builder.Environment)` adds the services (security, CORS, rate limiter, authentication, etc.).
2. `ServiceConfigurator.UseSecurityPipeline(app, config)`, called right after `builder.Build()`, adds the middleware in the right order: forwarded headers, security headers, exception handler, HSTS, HTTPS redirection, CORS, authentication, rate limiter, authorization.

```cs
WebApplication app = builder.Build();

ServiceConfigurator.UseSecurityPipeline(app, config);
// proxy
app.UseResponseCaching();

// seed and map endpoints...
```

API projects created before version 18.2.0 have a hand-written pipeline in `Program.cs`, from `app.UseForwardedHeaders(...)` (or `ServiceConfigurator.UseForwardedHeaders(app, config)`) to `app.UseAuthorization()`: replace it with the single `UseSecurityPipeline` call. This also fixes these issues of the old pipeline:

- the forwarded headers were trusted only from localhost, so that behind a dockerized proxy the API did not get the client IP address (breaking IP-based rate limiting) and the original scheme (so that HSTS was never sent).
- the rate limiter came before authentication, so that authenticated users were limited by IP address rather than by user name.
- the exception handler re-executed a non-existing `/Error` path.

Also remove any `ProxyController` defined in the API project itself: `Cadmus.Api.Controllers` already provides it (with the same `api/proxy` route), and two controllers with the same route make requests fail.

APIs which do not use `Cadmus.Api.Config` (like the bricks API) can use the lightweight `Cadmus.Api.Security` library directly: see the `SecurityConfigurator` methods `AddCadmusSecurity`, `AddCadmusCors`, `UseCadmusForwardedHeaders`, `UseSecurityHeaders`, `UseCadmusExceptionHandler` and `UseCadmusHttps`, and the `SafeProxyService` used by proxy endpoints.

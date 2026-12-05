---
title: "Creating Frontend App"
parent: "Developing Frontend"
layout: default
nav_order: 1
---

- [Creating Frontend App](#creating-frontend-app)
  - [1. Create Angular App](#1-create-angular-app)
  - [2. Install Packages](#2-install-packages)
  - [3. Setup Environment](#3-setup-environment)
  - [4. Fine-Tune Angular Settings](#4-fine-tune-angular-settings)
  - [5. Add Assets](#5-add-assets)
  - [6. Add Cadmus Infrastructure](#6-add-cadmus-infrastructure)
  - [7. Implement App Component](#7-implement-app-component)
  - [8. Configure Routes](#8-configure-routes)
  - [9. Configure App](#9-configure-app)
  - [10. Add Preview Styles](#10-add-preview-styles)
  - [11. Add Docker Support](#11-add-docker-support)
  - [12. Add Readme](#12-add-readme)
  - [13. Add Branding](#13-add-branding)

# Creating Frontend App

In what follows, `__PRJ__` is the placeholder for your Cadmus project's short name.

---

## 1. Create Angular App

▶️ (1) create a **new Angular app**: use SCSS rather than CSS, and don't enable SSR (as per default option):

```sh
ng new cadmus-__PRJ__-app
```

> If you are creating an app for the only purpose of developing component libraries in it, our convention is naming it as `-shell` rather than `-app`.

▶️ (2) change the package manager to `pnpm` by replacing the corresponding line in package.json with (update your pnpm version accordingly):

```json
"packageManager": "pnpm@12.6.0",
```

▶️ (3) enter the newly created directory and **add Angular Material** and **Angular localization package**:

```bash
cd cadmus-__PRJ__-app
ng add @angular/material
ng add @angular/localize
```

> For Angular Material, use a _custom theme_ or pick the theme you prefer, and answer Yes when prompted to _setup global typography_ styles. After installing, be sure that there is no prebuilt Angular Material style set in `angular.json`. The localization package instead is a development package which is required by some localization-ready components such as the authentication libraries (`@myrmidon/auth-jwt-*`). You can also just add the NPM package via `npm -i --save-dev @angular/localize`.

💡 The `$localize` function should be defined when running the schematics `ng add @angular/localize`. If you did not run it, or you have legacy code from older CLI apps, it might happen that you are missing some of the changes done by it. In this case, you might get an undefined error at runtime (or build time) for `$localize`, or an error like this:

```txt
core.mjs:40035 Uncaught Error: It looks like your application or one of its dependencies is using i18n.
Angular 9 introduced a global `$localize()` function that needs to be loaded.
Please run `ng add @angular/localize` from the Angular CLI.
(For non-CLI projects, add `import '@angular/localize/init';` to your `polyfills.ts` file.
For server-side rendering applications add the import to your `main.server.ts` file.)
```

In this case, ensure that these settings are properly configured:

1. you must have installed the NPM package `@angular/localize` (under `devDependencies`).
2. you must add `@angular/localize/init` to your `polyfills` in `angular.json` under `projects/NAME/architect/build/options` (and under `test/options`, if present), e.g. `"polyfills": ["@angular/localize/init"],`. New Angular apps are zoneless (their `app.config.ts` has `provideZonelessChangeDetection()`), so `zone.js` is not among the polyfills; if your app still uses zones, keep `"zone.js"` before it. In older code you might rather have a `polyfills.ts` file which is imported in `angular.json`; in this case, add the import there under the app imports.
3. ensure `main.ts` has the reference _at the very top_:

   ```ts
   /// <reference types="@angular/localize" />
   ```

4. in each `tsconfig` file (root `tsconfig.json`, `tsconfig.app.json`, `projects/LIB/tsconfig.lib.json`, `projects/LIB/tsconfig-prod.lib.json`) ensure that under `compilerOptions` you have:

```json
"types": [ "@angular/localize" ],
```

> While `tsconfig.lib.prod.json` typically extends from `tsconfig.lib.json`, it's meant for production builds and can override settings. Having the type declaration in both ensures consistent behavior across development and production builds.

▶️ (4) ensure to apply some [M3 theme](https://material.angular.io/guide/theming) in your app's `styles.scss`:

```scss
@use "@angular/material" as mat;
@import "preview-styles.css";

// A theme object is still needed for mat.typography-hierarchy(), which
// requires the internal structure produced by mat.define-theme().
$_theme: mat.define-theme(
  (
    color: (
      primary: mat.$azure-palette,
      tertiary: mat.$orange-palette,
      // color-scheme = use CSS light-dark() so one call covers both modes
      theme-type: color-scheme,
    ),
    typography: (
      brand-family: "Roboto",
      plain-family: "Roboto",
    ),
    density: (
      scale: 0,
    ),
  )
);

html {
  // Single mat.theme() call using theme-type: color-scheme.
  // All --mat-sys-* tokens are emitted as light-dark(lightValue, darkValue).
  // Light/dark mode is therefore driven entirely by the CSS color-scheme
  // property below — no second mat.theme() call needed.
  @include mat.theme(
    (
      color: (
        primary: mat.$azure-palette,
        tertiary: mat.$orange-palette,
        theme-type: color-scheme,
      ),
      typography: (
        brand-family: "Roboto",
        plain-family: "Roboto",
      ),
      density: 0,
    )
  );

  // Light by default; toggled to dark by ThemeService via .dark-mode class.
  color-scheme: light;
  background-color: var(--mat-sys-surface);
  color: var(--mat-sys-on-surface);

  &.dark-mode {
    color-scheme: dark;
    // No second mat.theme() needed — light-dark() resolves automatically.
  }
}

// Apply Material typography scale to .mat-typography (on <body>) and to
// native h1–h6 elements contained within it.
@include mat.typography-hierarchy($_theme);

html,
body {
  height: 100%;
}
body {
  margin: 0;
}

// ── Semantic color utility classes ───────────────────────────────────────────
// These override the CSS custom properties that Angular Material components
// read, so they work correctly in both light and dark mode.

// mat-flat-button (M3 "filled" button)
// Note: in M3 the default filled button already uses the primary color.
// The .mat-primary override here is a no-op in practice but kept for
// explicit symmetry with the other classes.
[mat-flat-button].mat-primary {
  --mat-button-filled-container-color: var(--mat-sys-primary);
  --mat-button-filled-label-text-color: var(--mat-sys-on-primary);
}
[mat-flat-button].mat-error,
[mat-flat-button].mat-warn {
  --mat-button-filled-container-color: var(--mat-sys-error);
  --mat-button-filled-label-text-color: var(--mat-sys-on-error);
}
[mat-flat-button].mat-accent {
  --mat-button-filled-container-color: var(--mat-sys-tertiary);
  --mat-button-filled-label-text-color: var(--mat-sys-on-tertiary);
}

// mat-icon-button — class on the <button> element
[mat-icon-button].mat-primary {
  --mat-icon-button-icon-color: var(--mat-sys-primary);
}
[mat-icon-button].mat-error,
[mat-icon-button].mat-warn {
  --mat-icon-button-icon-color: var(--mat-sys-error);
}
[mat-icon-button].mat-accent {
  --mat-icon-button-icon-color: var(--mat-sys-tertiary);
}

// mat-icon — class on the <mat-icon> element
// The component reads --mat-icon-color; its own compiled rule
// "mat-icon.mat-primary { color: var(--mat-icon-color, inherit) }" picks up the value.
mat-icon.mat-primary {
  --mat-icon-color: var(--mat-sys-primary);
}
mat-icon.mat-error,
mat-icon.mat-warn {
  --mat-icon-color: var(--mat-sys-error);
}
mat-icon.mat-accent {
  --mat-icon-color: var(--mat-sys-tertiary);
}

// ── Background + foreground helpers ──────────────────────────────────────────
// .bg-mat-primary is used on mat-toolbar and any element that should have a
// primary-colored background. Beyond the background itself, we must also
// override the component-level tokens that child mat-button and mat-icon-button
// use for their own text/icon colors — otherwise text buttons inside a primary
// toolbar show blue-on-blue (their default --mat-sys-primary label color).
.bg-mat-primary {
  background-color: var(--mat-sys-primary) !important;
  color: var(--mat-sys-on-primary) !important;

  // Toolbar's own text token (used for non-button content such as the title)
  --mat-toolbar-container-text-color: var(--mat-sys-on-primary);

  // Text buttons inside the toolbar
  --mat-button-text-label-text-color: var(--mat-sys-on-primary);
  --mat-button-text-state-layer-color: var(--mat-sys-on-primary);

  // Icon buttons inside the toolbar (unless a more-specific override like
  // .mat-error is also present on the button — that still takes precedence)
  --mat-icon-button-icon-color: var(--mat-sys-on-primary);
  --mat-icon-button-state-layer-color: var(--mat-sys-on-primary);

  // Standalone mat-icon elements inside the element
  --mat-icon-color: var(--mat-sys-on-primary);
}

// Generic text-color helpers for non-Material HTML elements
.mat-primary {
  color: var(--mat-sys-primary);
}
.mat-error,
.mat-warn {
  color: var(--mat-sys-error);
}
.mat-accent {
  color: var(--mat-sys-tertiary);
}
```

> This configuration allows to use Cadmus libraries with classes `mat-primary`, `mat-warn` (or `mat-error`), and `mat-accent` without using legacy compatibility mixins. Since Angular 18 the color directive (which automatically changed the target component's theme) has been removed, and you could use compatibility mixins; but these have side effects. In the approach used here, we just create different themes for color variants. In M2 Cadmus I used classes `mat-primary` for emphasized components and `mat-warn` for warn/error components. In M3 I have a default theme, an error theme corresponding to mat-warn, and an accent theme corresponding to mat-primary (and mat-accent).

💡 If you are dealing with an existing app using CSS rather than SCSS:

1. rename `styles.css` to `styles.scss`.
2. in `angular.json`, rename `styles.css` in `styles.scss` in the `styles` array.
3. configure Angular CLI to Use SCSS for new components: in `angular.json`, locate the `schematics` section. If it doesn't exist, add it under your project's root. Add or update the `@schematics/angular:component` section to specify scss as the default style extension:

```json
"schematics": {
  "@schematics/angular:component": {
    "style": "scss"
  }
}
```

---

## 2. Install Packages

▶️ 1. Install the typical Cadmus packages via NPM:

```bash
pnpm i @auth0/angular-jwt @myrmidon/auth-jwt-admin @myrmidon/auth-jwt-login @myrmidon/cadmus-api @myrmidon/cadmus-core @myrmidon/cadmus-graph-ui-ex @myrmidon/cadmus-graph-pg-ex @myrmidon/cadmus-item-editor @myrmidon/cadmus-item-list @myrmidon/cadmus-item-search @myrmidon/cadmus-preview-pg @myrmidon/cadmus-preview-ui @myrmidon/cadmus-profile-core @myrmidon/cadmus-thesaurus-store @myrmidon/cadmus-profile-editor @myrmidon/cadmus-profile-import @myrmidon/cadmus-text-segment @myrmidon/cadmus-ui-history @myrmidon/cadmus-ui-diff @myrmidon/timeline-view jsondiffpatch

pnpm i @myrmidon/cadmus-part-general-pg @myrmidon/cadmus-part-general-ui @myrmidon/cadmus-part-philology-pg @myrmidon/cadmus-part-philology-ui

pnpm i @myrmidon/cadmus-refs-asserted-chronotope @myrmidon/cadmus-flags-pg @myrmidon/cadmus-flags-ui @myrmidon/cadmus-refs-asserted-ids @myrmidon/cadmus-refs-assertion @myrmidon/cadmus-refs-decorated-ids @myrmidon/cadmus-refs-doc-references @myrmidon/cadmus-refs-external-ids @myrmidon/cadmus-refs-historical-date @myrmidon/cadmus-refs-lookup @myrmidon/cadmus-refs-proper-name @myrmidon/cadmus-state @myrmidon/cadmus-text-block-view @myrmidon/cadmus-thesaurus-editor @myrmidon/cadmus-thesaurus-list @myrmidon/cadmus-thesaurus-ui @myrmidon/cadmus-ui @myrmidon/cadmus-ui-flag-set @myrmidon/ngx-mat-tools @myrmidon/ngx-tools @myrmidon/paged-data-browsers ts-md5 echarts

pnpm i @myrmidon/cadmus-text-ed @myrmidon/cadmus-text-ed-md @myrmidon/cadmus-text-ed-txt

pnpm i @myrmidon/cadmus-refs-decorated-counts @myrmidon/cadmus-ui-note-set @myrmidon/cadmus-mat-physical-size @myrmidon/cadmus-mat-physical-state
```

> 💡 You might also want to append these libraries for **ARM CPU** compatibility (update versions accordingly):

```json
  "optionalDependencies": {
    "@rollup/rollup-win32-arm64-msvc": "^4.60.1"
  },
  "pnpm": {
    "overrides": {
      "rollup": "npm:@rollup/wasm-node"
    }
  }
```

The above packages are fairly typical, but you might well omit those you are not interested in, e.g. general parts or philology parts, or some [bricks](https://github.com/vedph/cadmus-bricks-shell-v3).

> 💡 If you want some data statistics in your editor, also do:

1. `pnpm i ngx-echarts echarts @myrmidon/cadmus-statistics`
2. remember to configure echarts adding in `app.config.ts` under `providers`:

```ts
import { NgxEchartsModule } from 'ngx-echarts';

// in providers array:
    importProvidersFrom(
      NgxEchartsModule.forRoot({
        echarts: () => import('echarts'),
      })
    ),
```

▶️ 2. Typically you will also need the **Monaco editor** (used by editors like the note and comment parts), and `marked` for rendering **Markdown**:

```bash
pnpm i monaco-editor@~0.47.0 @jean-merelis/ngx-monaco-editor marked
```

⚠️ Install the `monaco-editor` version required by the wrapper (here `0.47.x`), not the latest one. Monaco also needs its assets in `angular.json` and a loader provider in `app.config.ts`, while the text editing plugins installed above (`@myrmidon/cadmus-text-ed*`) need their configuration in `app.config.ts`: follow [Using Monaco Editor](monaco) for all these steps.

---

## 3. Setup Environment

This step is essential to let the frontend find the server, while allowing us to manually edit this URI after a Docker image has been built, when [deploying](../../deploy/app#4-configure-frontend-app) the web app.

▶️ (1) under `public` add an `env.js` file for project-dependent environment variables, with this content (replace the port number, in this sample 60849, with your backend API port number):

```js
// https://www.jvandemo.com/how-to-use-environment-variables-to-configure-your-angular-application-without-a-rebuild/
(function (window) {
  window.__env = window.__env || {};

  // environment-dependent settings
  window.__env.apiUrl = "http://localhost:60849/api/";
  window.__env.version = "0.0.1";
  // enable thesaurus import in thesaurus list for admins
  window.__env.thesImportEnabled = true;
  // enable item metadata builders in item editor
  window.__env.hasMetadataBuilders = true;
  // enable history
  window.__env.historyEnabled = true;

  // context help for part/fragment editors: URL template with placeholders
  // {typeId}, {roleId}, {frRoleId}, {separator}, and optional [...] groups
  window.__env.helpUrlTemplate = [
    // TODO: add your project-specific or language-specific help here to override default
    // the default fallback help
    "https://vedph.github.io/cadmus-help[-{language}]/parts/{typeId}{separator}{roleId}{separator}{frRoleId}.html",
  ];

  // separator for {separator} (default: __)
  // window.__env.helpUrlSeparator = "__";
  // set to false to skip checking page availability (e.g. when CORS is not allowed)
  window.__env.helpUrlCheck = true;

  // UI branding: staging, dev, production (default)
  window.__env.branding = "production";
})(this);
```

> 💡 You might need additional settings here, like e.g. a Mapbox GL API token, a Geonames account name, a MUFI root URI, etc. If you use the taxonomy parts (`@myrmidon/cadmus-part-taxo-*`), also add `window.__env.taxoUrl` with the URL of the taxonomy API, which is read by its client (`@myrmidon/taxo-store-api`).

📖 The `helpUrl*` settings add a help button to part and fragment editors, linking to a page about each editor. When `helpUrlTemplate` is not set, no button is shown. See the [shell's changelog](https://github.com/vedph/cadmus-shell-v3/blob/master/CHANGELOG.md#context-help-configuration) for the placeholders, the fallback from role-specific pages to the type page, and examples.

📖 If you are going to use the [external bibliography API](https://github.com/vedph/cadmus_biblioapi), also add its URL here, e.g.:

```js
window.__env.biblioApiUrl = "http://localhost:60058/api/";
```

In this case typically you will also need to install the bibliography packages:

```bash
npm i @myrmidon/cadmus-biblio-core @myrmidon/cadmus-biblio-api @myrmidon/cadmus-biblio-ui @myrmidon/cadmus-part-biblio-ui @myrmidon/cadmus-part-biblio-pg --force
```

Later, in your app's `part-editor-keys.ts`, remember to _setup the route to the bibliography part editor_ like:

```ts
import { EXT_BIBLIOGRAPHY_PART_TYPEID } from "@myrmidon/cadmus-part-biblio-ui";
const BIBLIO = "biblio";
// ...

export const PART_EDITOR_KEYS: PartEditorKeys = {
  [EXT_BIBLIOGRAPHY_PART_TYPEID]: {
    part: BIBLIO,
  },
  // ... etc.
};
```

If you need to keep some settings private, like e.g. Zotero account credentials, add an `env.local.js` file in the same folder with just those options you want to override in `env.js`. For instance, if in your `env.js` you had these settings:

```js
// ...
// Zotero
window.__env.zoteroApiKey = "TODO:YOUR_ZOTERO_KEY";
window.__env.zoteroUserId = "TODO:YOUR_ZOTERO_USER_ID";
window.__env.zoteroLibraryId = "TODO:YOUR_ZOTERO_LIBRARY_ID";
// ...
```

then in your `env.local.js` you would have (replace placeholders with your real account data):

```js
// development overrides for env.js
// DO NOT COMMIT THIS FILE TO THE REPOSITORY

// Zotero
window.__env.zoteroApiKey = "yourapikey";
window.__env.zoteroUserId = "youruserid";
window.__env.zoteroLibraryId = "yourlibraryid";
```

> ⚠️ In this case, ensure you exclude this `env.local.js` from your repository by adding it to the `.gitignore` file:

```txt
# Environment files
env.local.js
```

▶️ (2) in `src/index.html` add an import for `env.js` to your `head` element, and also add a script to deal with local settings override if using `env.local.js`:

```html
<head>
  ...
  <script src="env.js"></script>

  <!-- ADD THIS IF YOU USE env.local.js -->
  <script>
    // check if a local environment file exists and load it
    function loadLocalEnv() {
      var script = document.createElement("script");
      script.onload = function () {
        console.log("Loaded local environment overrides.");
      };
      script.onerror = function () {
        console.warn("Local environment file not found, using default values.");
      };
      script.src = "env.local.js";
      document.head.appendChild(script);
    }
    loadLocalEnv();
  </script>
</head>
```

💡 Also, you can change the web app's `title` in `head` to a more human-friendly name, and paste some CSS and HTML for a fancy loading message:

```html
<html>
  <head>
    ...
    <style>
      .loading-wrapper {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        background-color: #fff;
        z-index: 9999;
        font-family: "Roboto", sans-serif;
        color: #3f51b5;
        text-align: center;
      }
      .app-loading {
        font-size: 1.5rem;
        margin-bottom: 20px;
        font-weight: 300;
      }
      .spinner {
        border: 4px solid rgba(63, 81, 181, 0.1);
        border-radius: 50%;
        border-top: 4px solid #3f51b5;
        width: 40px;
        height: 40px;
        animation: spin 1s linear infinite;
      }
      @keyframes spin {
        0% {
          transform: rotate(0deg);
        }
        100% {
          transform: rotate(360deg);
        }
      }
    </style>
  </head>
  <body class="mat-typography">
    <app-root>
      <div class="loading-wrapper">
        <div class="app-loading">Loading Cadmus __PRJ__...</div>
        <div class="spinner"></div>
      </div>
    </app-root>
  </body>
</html>
```

## 4. Fine-Tune Angular Settings

This is suggested to avoid nasty warnings after compilation.

▶️ (1) In `angular.json` you will typically have to raise the warning limits for your `budgets` size if getting a warning after building. Cadmus apps include many libraries, so their initial bundle is larger than the CLI default limits. For instance, the shell uses these limits in `projects/NAME/architect/build/configurations/production`:

```json
"budgets": [
  {
    "type": "initial",
    "maximumWarning": "5MB",
    "maximumError": "6MB"
  },
  {
    "type": "anyComponentStyle",
    "maximumWarning": "4kB",
    "maximumError": "8kB"
  }
],
```

▶️ (2) if the build warns about CommonJS dependencies (e.g. those used by the graph editor, like `dagre` or `webcola`), list them in `allowedCommonJsDependencies` under `build/options`.

## 5. Add Assets

This is optional and depends on your visuals.

▶️ (1) copy the required icons and images in `public/img`: usually they are `logo-white-40.png` for the top bar logo (you can use your own), and a couple of banner images for the homepage (`banner-512.jpg`, `banner-1024.jpg`). The logo is used in the `app.component`'s template for the main toolbar, while banner images are used in the default homepage placeholder.

▶️ (2) also, if using [lookup sets](https://github.com/vedph/cadmus-bricks-shell-v3/blob/master/projects/myrmidon/cadmus-refs-lookup/README.md#lookup-set), typically you will also need an icon for each lookup source, e.g. VIAF, GeoNames, etc. You can find some of these icons in the image folder of the [Cadmus shell app](https://github.com/vedph/cadmus-shell-v3/tree/master/public/img).

---

## 6. Add Cadmus Infrastructure

▶️ (1) add some extension points, optionally adding new entries for your new parts (see [dynamic lookup](https://github.com/vedph/cadmus_doc/blob/master/core/dynamic-lookup)):

- 📁 `src/app/index-lookup-definitions.ts` with this content:

```ts
import { IndexLookupDefinitions } from "@myrmidon/cadmus-core";

export const INDEX_LOOKUP_DEFINITIONS: IndexLookupDefinitions = {};
```

You can add to the definitions object all the pin-based lookup definitions you will need in your project, e.g.:

```ts
// ...
import { METADATA_PART_TYPEID } from "@myrmidon/cadmus-part-general-ui";

export const INDEX_LOOKUP_DEFINITIONS: IndexLookupDefinitions = {
  // item's metadata
  meta_eid: {
    typeId: METADATA_PART_TYPEID,
    name: "eid",
  },
};
```

- 📁 `src/app/item-browser-keys.ts` with this content:

```ts
/**
 * Mapping between item browser keys and their routes, used to avoid
 * long and complex names in the route by replacing the ID with an alias.
 */
export const ITEM_BROWSER_KEYS = {
  // e.g. ['it.vedph.item-browser.mongo.hierarchy']: 'hierarchy'
};
```

- 📁 `src/app/part-editor-keys.ts`: this is the only file with a real content, the others being just extension points. You must specify here the connection of each part or fragment ID with its hosting library in constant `PART_EDITOR_KEYS`. This object has a property named after each part/fragment type ID, with a value equal to an object with `part` equal to the library ID, and optionally `fragments` (when the part is a layer part). This property is an object with a property for each fragment type for the layer part, named after the fragment type ID, with a value equal to the library ID.

> ⚠️ If using external bibliography, remember to [add the route](#3-setup-environment) for its editor.

▶️ (2) copy these folders (each corresponding to an app's page component) into your app's `src/app` folder from the [reference project](https://github.com/vedph/cadmus-shell-v3):

- `home` (adjust the homepage contents according to your project)
- `login-page`
- `manage-users-page`
- `register-user-page`
- `reset-password`

Optionally you can add these other pages:

- the **statistics page** from `edit-frame-stats-page` and its route in `app.routes.ts` (this requires `@myrmidon/cadmus-statistics`):

```ts
  {
    path: 'stats',
    component: EditFrameStatsPageComponent,
    canActivate: [jwtGuard],
  },
```

- the **facets view page** from `facet-graph-page` and its route in `app.routes.ts` (this requires `@myrmidon/cadmus-profile-view`):

```ts
  // cadmus - profile view
  {
    path: 'facets/graph',
    loadComponent: () =>
      import('./facet-graph-page/facet-graph-page.component').then(
        (module) => module.FacetGraphPageComponent,
      ),
    canActivate: [jwtGuard],
  },
```

You can then add the corresponding menu items in `app.html` as you wish, e.g.:

```html
<!-- graph menu -->
<button
  type="button"
  mat-button
  routerLink="/facets/graph"
  matTooltip="Overview of the defined items and parts"
>
  Facets
</button>

<!-- stats menu -->
<button type="button" mat-button routerLink="/stats">Stats</button>
```

---

## 7. Implement App Component

The default app component must be updated with a code like that found in the [Cadmus shell](https://github.com/vedph/cadmus-shell-v3/tree/master/src/app):

- [app.component.ts](https://github.com/vedph/cadmus-shell-v3/blob/master/src/app/app.component.ts)
- [app.component.html](https://github.com/vedph/cadmus-shell-v3/blob/master/src/app/app.component.html)
- [app.component.scss](https://github.com/vedph/cadmus-shell-v3/blob/master/src/app/app.component.scss)

---

## 8. Configure Routes

Setup your routes in [app.routes.ts](https://github.com/vedph/cadmus-shell-v3/blob/master/src/app/app.routes.ts). As you can see from that code, most routes target a single standalone component (directly via `component`, or lazily via `loadComponent`), while some of them lazily load a set of routes exported by a library (via `loadChildren`). This happens for the libraries whose components have their own sub-routes, like the general or philologic parts (e.g. `CADMUS_PART_GENERAL_PG_ROUTES`), and for your own part/fragment libraries (see [creating libraries](app-lib#routes-in-the-app)):

```ts
{
  path: 'items/:iid/general',
  loadChildren: () =>
    import('@myrmidon/cadmus-part-general-pg').then(
      (module) => module.CADMUS_PART_GENERAL_PG_ROUTES,
    ),
  canActivate: [jwtGuard],
},
```

Routes are protected by the guards from `@myrmidon/auth-jwt-login` (e.g. `jwtGuard` for any logged-in user, `jwtAdminGuard` for administrators) and from Cadmus (`editorGuard` from `@myrmidon/cadmus-api`, for verified users with the admin or editor role; `pendingChangesGuard` from `@myrmidon/cadmus-core`, for editors with unsaved changes).

Starting from that template, add all the routes you need, and remove those you don't need.

---

## 9. Configure App

Finally, add to [app.config.ts](https://github.com/vedph/cadmus-shell-v3/blob/master/src/app/app.config.ts) the required services. You can start from this template, and optionally add more providers if required. Typically it provides:

- zoneless change detection (`provideZonelessChangeDetection()`), the router with your routes, the native date adapter, and the HTTP client with the JWT interceptor (`jwtInterceptor` from `@myrmidon/auth-jwt-login`);
- the Monaco loader and the text editing plugins with their key bindings (see [Using Monaco Editor](monaco));
- the Cadmus extension points: `PART_EDITOR_KEYS`, `INDEX_LOOKUP_DEFINITIONS` and `ITEM_BROWSER_KEYS` (see [6](#6-add-cadmus-infrastructure)), provided under the string keys `partEditorKeys`, `indexLookupDefinitions` and `itemBrowserKeys`, as in the template;
- optional services, like ECharts for statistics (see [2](#2-install-packages)), the configuration of lookup providers (e.g. `GEONAMES_USERNAME_TOKEN`), or URLs which must not get the JWT token (`AUTH_JWT_EXCLUDED_URLS`, e.g. for the VIAF lookup).

---

## 10. Add Preview Styles

If using preview:

▶️ (1) add the corresponding styles in [preview-styles.css](https://github.com/vedph/cadmus-shell-v3/blob/master/src/preview-styles.css).
▶️ (2) import this file in your app's `styles.scss`:

```scss
@import "preview-styles.css";
```

---

## 11. Add Docker Support

You can add Docker support to create an image of your frontend app. Use as templates the files in the reference shell app:

- 📁 [Dockerfile](https://github.com/vedph/cadmus-shell-v3/blob/master/Dockerfile) using NGINX to serve the Angular app:

```dockerfile
# TODO: use latest version
FROM nginx:1.31.10-alpine

COPY nginx.conf /etc/nginx/nginx.conf
RUN rm /etc/nginx/conf.d/default.conf

WORKDIR /usr/share/nginx/html
COPY dist/cadmus-__PRJ__-app/browser/ .

EXPOSE 80
```

- 📁 [nginx.conf](https://github.com/vedph/cadmus-shell-v3/blob/master/nginx.conf): the NGINX configuration for serving the web app from the Docker container:

```conf
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
  worker_connections 1024;
}

http {
  include /etc/nginx/mime.types;
  # ES modules (e.g. maplibre-gl-worker.mjs) must be served as JavaScript
  types {
    application/javascript mjs;
  }
  default_type application/octet-stream;

  log_format main '$remote_addr - $remote_user [$time_local] "$request" '
  '$status $body_bytes_sent "$http_referer" '
  '"$http_user_agent" "$http_x_forwarded_for"';

  access_log /var/log/nginx/access.log main;

  sendfile on;

  keepalive_timeout 65;

  server {
    listen 80;
    listen [::]:80;
    server_name localhost;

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
}
```

- 📁 `docker-compose.yml`. The template here can be used for development; refer to [deployment](../../deploy/app#1-prepare-docker-compose-script) for more settings and details.

```yml
services:
  # MongoDB
  cadmus-__PRJ__-mongo:
    image: mongo
    container_name: cadmus-__PRJ__-mongo
    environment:
      - MONGO_DATA_DIR=/data/db
      - MONGO_LOG_DIR=/dev/null
    command: mongod --logpath=/dev/null
    ports:
      - 127.0.0.1:27017:27017
    networks:
      - cadmus-__PRJ__-network

  # PostgreSQL
  cadmus-__PRJ__-pgsql:
    image: postgres
    container_name: cadmus-__PRJ__-pgsql
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=postgres
    ports:
      - 127.0.0.1:5432:5432
    networks:
      - cadmus-__PRJ__-network

  # Cadmus __PRJ__ API
  cadmus-__PRJ__-api:
    image: vedph2020/cadmus-__PRJ__-api:0.0.1
    container_name: cadmus-__PRJ__-api
    ports:
      # TODO: change 5080 with your API port in the host
      - 127.0.0.1:5080:8080
    depends_on:
      - cadmus-__PRJ__-mongo
      - cadmus-__PRJ__-pgsql
    environment:
      - ASPNETCORE_URLS=http://+:8080
      - CONNECTIONSTRINGS__DEFAULT=mongodb://cadmus-__PRJ__-mongo:27017/{0}
      - CONNECTIONSTRINGS__AUTH=Server=cadmus-__PRJ__-pgsql;port=5432;Database={0};User Id=postgres;Password=postgres;Include Error Detail=True
      - CONNECTIONSTRINGS__INDEX=Server=cadmus-__PRJ__-pgsql;port=5432;Database={0};User Id=postgres;Password=postgres;Include Error Detail=True
      - SERILOG__CONNECTIONSTRING=mongodb://cadmus-__PRJ__-mongo:27017/{0}-log
      - STOCKUSERS__0__PASSWORD=P4ss-W0rd!
      - SEED__DELAY=20
      - MESSAGING__APIROOTURL=http://cadmusapi.azurewebsites.net
      - MESSAGING__APPROOTURL=http://cadmusapi.com/
      - MESSAGING__SUPPORTEMAIL=support@cadmus.com
    networks:
      - cadmus-__PRJ__-network

  # Cadmus __PRJ__ App
  cadmus-app:
    image: vedph2020/cadmus-__PRJ__-app:0.0.1
    container_name: cadmus-__PRJ__-app
    ports:
      - 127.0.0.1:4200:80
    depends_on:
      - cadmus-__PRJ__-api
    networks:
      - cadmus-__PRJ__-network

networks:
  cadmus-__PRJ__-network:
    driver: bridge
```

> ⚠️ If using bibliography API, add its service to the compose stack too.

- 📁 `dockerignore`:

```txt
e2e
node_modules
src
```

---

## 12. Add Readme

Finally you can use a README template like this:

```md
- [models](https://github.com/vedph/cadmus-__PRJ__)
- [API](https://github.com/vedph/cadmus-__PRJ__-api)

## Docker

🐋 Quick Docker image build:

1. `pnpm run build-lib` (only if the workspace has its own libraries)
2. update version in `env.js` and `ng build`
3. `docker build . -t vedph2020/cadmus-__PRJ__-app:0.0.1 -t vedph2020/cadmus-__PRJ__-app:latest` (replace with the current version).
```

---

## 13. Add Branding

Sometimes you host multiple instances of the same editor, e.g. in a staging vs. production environment. In this case, you can conditionally change the toolbar color as follows.

(1) in `env.js` add a `branding` variable and set it to the desired value:

```js
(function (window) {
  window.__env = window.__env || {};
  // ... etc.

  // UI branding: staging, dev, production (default)
  window.__env.branding = "production";
```

(2) in `styles.scss` add:

```scss
.env-branded-toolbar {
  // Use a variable that we will set via [style.--app-env-color]
  background-color: var(--app-env-color, var(--mat-sys-primary)) !important;

  // Ensure the text color contrasts correctly.
  // If the background is a 'sys' color, the 'on-sys' color is its natural pair.
  color: var(--app-env-on-color, var(--mat-sys-on-primary)) !important;

  // Apply the same logic to internal component tokens (as you did in your original code)
  --mat-toolbar-container-text-color: var(
    --app-env-on-color,
    var(--mat-sys-on-primary)
  );
  --mat-icon-button-icon-color: var(
    --app-env-on-color,
    var(--mat-sys-on-primary)
  );
  --mat-button-text-label-text-color: var(
    --app-env-on-color,
    var(--mat-sys-on-primary)
  );
}
```

(3) in `app.ts` (`app.component.ts` in apps created with older Angular CLI versions) change your code to provide branding:

```ts
// this assumes you inject private _env: EnvService in ctor:
export class App {
  // ...
  public readonly branding = computed(() => {
    switch (this._env.get('branding')) {
      case 'staging':
        return {
          bg: 'var(--mat-sys-tertiary)',
          text: 'var(--mat-sys-on-tertiary)',
        };
      case 'dev':
        return {
          bg: 'var(--mat-sys-error)',
          text: 'var(--mat-sys-on-error)',
        };
      default: // Production
        return {
          bg: 'var(--mat-sys-primary)',
          text: 'var(--mat-sys-on-primary)',
        };
    }
  });
```

(4) in `app.html` (or `app.component.html`) change the class of the `mat-toolbar`:

```html
<mat-toolbar
  class="env-branded-toolbar"
  [style.--app-env-color]="branding().bg"
  [style.--app-env-on-color]="branding().text"
></mat-toolbar>
```

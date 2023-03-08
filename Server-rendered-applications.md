Astro PWA allows you to build stateful, server-rendered applications (i.e, no client-side JS required) using an extremely simple API.

## Why would I use this?

Building stateful Astro apps isn't easy. You need to:

- Make sure your data is unique, safe, and isolated per request and user
- Make sure your communication with the server is secure from Cross Site Request Forgery (CSRF/XSRF)
- Make all of your server-side data available to all of your pages/components.

Astro PWA gives you all of this for free, in an extremely simple and small API.

## Getting started

Install the integration:

```
npm install astro-pwa
```

Add it to your Astro config:

```
import { defineConfig } from 'astro/config';
import { pwaIntegration } from 'astro-pwa';

// https://astro.build/config
export default defineConfig({
  integrations: [pwaIntegration()],
})
```

Then create a layout for your PWA at `src/layouts/AppLayout.astro:

```
---
import SPA from 'astro-pwa/SPA.astro'
import { createPageRoutesFromGlob } from 'astro-pwa'

export interface Props {
  title: string
}

const { title } = Astro.props
const routes = await createPageRoutesFromGlob(Astro.glob('../pages/app/**/*.astro'))
---
<html>
  <head>
    <title>{title}</title>
  </head>
  <body>
    <SPA routes={routes} output="server">
      <slot />
    </SPA>
  </body>
</html>
```

> Ensure you set `output` to `server` on the `SPA` component! This enables persistence on the server.

Next, create a home for your app `src/pages/app/index.astro`, importing `AppLayout` from `'src/layouts/AppLayout.astro`:

```
---
import AppLayout from '../../layouts/AppLayout.astro'
---
<AppLayout>
  <h1>Hello world</h1>
  <p>I'm alive!</p>
</AppLayout>
```

## Adding interactivity

Now that we've got everything basic "plumbed", it's time to add interactivity.

We'll add a simple dark mode toggle to the page that persists for the user's session.

To start, let's add the CSS to support this to our `AppLayout`:

```
---
import SPA from 'astro-pwa/SPA.astro'
import { createPageRoutesFromGlob } from 'astro-pwa'

export interface Props {
  title: string
}

const { title } = Astro.props
const routes = await createPageRoutesFromGlob(Astro.glob('../pages/app/**/*.astro'))
---
<html>
  <head>
    <title>{title}</title>
    <style is:global>
      @media (prefers-color-scheme: light) {
        body {
          background-color: white;
          text-color: black;
        }
      }

      @media (prefers-color-scheme: dark) {
        body {
         background-color: black;
         text-color: white;
        }
      }

      body.light {
        background-color: white;
        text-color: black;
      }

      body.dark {
        background-color: black;
        text-color: white;
      }
    </style>
  </head>
  <body>
    <SPA routes={routes} output="server">
      <slot />
    </SPA>
  </body>
</html>
```

Next, we'll create a [store](https://github.com/chrisdmacrae/astro-pwa/wiki/stores) at `src/stores/app.js` to track the state of the toggle:

```
export const appStore = createStore('app', { theme: 'system' })

export const toggleTheme = () => {
  const currentTheme = appStore.get().theme
  const isSystemDark = window && window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches
  const isDark = theme === 'dark' || isSystemDark
  const newTheme = appStore.setKey('theme', isDark ? 'dark' : 'light')

  if (window && window.document) {
    const body = window.document.querySelector('body')

    body.classList.toggle('dark')
  }

  return newTheme
}
```

Then we'll use it on the server to set the theme on the `body` element:

```
---
import SPA from 'astro-pwa/SPA.astro'
import { useStore, createPageRoutesFromGlob } from 'astro-pwa'
import { appStore } from '../stores/app'

export interface Props {
  title: string
}

const { title } = Astro.props
const { theme } = useStore(appStore)
const routes = await createPageRoutesFromGlob(Astro.glob('../pages/app/**/*.astro'))
---
<html>
  <head>
    <title>{title}</title>
    <style is:global>
      body {
        background-color: white;
        text-color: black;
      }

      body.dark {
        background-color: black;
        text-color: white;
      }

      @media (prefers-color-scheme: dark) {
        body {
         background-color: black;
         text-color: white;
        }
      }
    </style>
  </head>
  <body class={theme}>
    <SPA routes={routes} stores={[appStore]} output="server">
      <slot />
    </SPA>
  </body>
</html>
```

> Make sure you add `stores={[appStore]}` to the `SPA` component! This ensures that server data is sent to the client.

Then, we'll use it to our `AppLayout` in client-side JS to handle setting up toggles for the theme:

```
---
import SPA from 'astro-pwa/SPA.astro'
import { useStore, createPageRoutesFromGlob } from 'astro-pwa'
import { appStore } from '../stores/app'

export interface Props {
  title: string
}

const { title } = Astro.props
const { theme } = useStore(appStore)
const routes = await createPageRoutesFromGlob(Astro.glob('../pages/app/**/*.astro'))
---
<html>
  <head>
    <title>{title}</title>
    <style is:global>
      @media (prefers-color-scheme: light) {
        body {
          background-color: white;
          text-color: black;
        }
      }

      @media (prefers-color-scheme: dark) {
        body {
         background-color: black;
         text-color: white;
        }
      }

      body.light {
        background-color: white;
        text-color: black;
      }

      body.dark {
        background-color: black;
        text-color: white;
      }
    </style>
  </head>
  <body class={theme}>
    <SPA routes={routes} stores={[appStore]} output="server">
      <slot />

      <script>
        import { useStore } from 'astro-pwa'
        import { appStore, toggleTheme } from '../stores/app'

        useStore(appStore)

        const toggleElements = document.querySelectorAll('[data-theme-toggle]')
        toggleElements.forEach(el => {
          el.addEventListener('click', () => toggleTheme())
        })
      </script>
    </SPA>
  </body>
</html>
```

## Using client-side frameworks

A tutorial for using each client side framework is coming soon!
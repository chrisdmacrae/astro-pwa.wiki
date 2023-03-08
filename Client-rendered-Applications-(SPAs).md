Astro PWA allows you to build stateful, client-rendered applications (i.e, a single page application) using an extremely simple API.

## Why would I use this?

Building client-side Astro apps isn't easy. You need to:

- Somehow manage not refreshing the page when navigating between pages, otherwise you lose all client-side state
- Somehow manage to make your app page routing aware (or you need to roll your own router)
- And _so much more_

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

```
---
import SPA from 'astro-pwa/SPA.astro'
import { getPageRoutesFromGlob } from 'astro-pwa'

export interface Props {
  title: string
}

const { title } = Astro.props
const routes = await getPageRoutesFromGlob('../pages/app/**/*.astro')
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

Next, create a home for your app `src/pages/app/index.astro`, importing `AppLayout` from `'src/layouts/AppLayout.astro`:

```
---
import AppLayout from '../layouts/AppLayout.astro'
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
import { getPageRoutesFromGlob } from 'astro-pwa'

export interface Props {
  title: string
}

const { title } = Astro.props
const routes = await getPageRoutesFromGlob('../pages/app/**/*.astro')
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

```
---
import SPA from 'astro-pwa/SPA.astro'
import { getPageRoutesFromGlob } from 'astro-pwa'
import { appStore } from '../stores/app'

export interface Props {
  title: string
}

const { title } = Astro.props
const { theme } = useStore(appStore)
const routes = await getPageRoutesFromGlob('../pages/app/**/*.astro')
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
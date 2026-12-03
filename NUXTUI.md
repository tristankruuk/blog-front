## Install Nuxt UI package

Requires tailwindcss as a dependency.

```powershell
bun add @nuxt/ui tailwindcss
```
<br>

## Add the Nuxt UI module in `nuxt.config.ts`

Register the Nuxt UI module and include the main CSS file.

```powershell
export default defineNuxtConfig({
  modules: ['@nuxt/ui'],
  css: ['~/assets/css/main.css']
})
```
<br>

## Import Tailwind CSS and Nuxt UI in `main.css`

Create the app/assets/css/main.css file and add the following imports:

```powershell
@import "tailwindcss";
@import "@nuxt/ui";
```
<br>

## Wrap `app.vue` with UI component

`<UApp>` component must be placed inside the `<template>` block. <br>
All other elements and components should to be nested inside `<UApp>`. <br>

#### Example:

```powershell
<template>
  <UApp>
    <NuxtPage />
  </UApp>
</template>
```
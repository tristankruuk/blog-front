<template>
  <div>
    <nav>
      <ul>
        <li><NuxtLink to="/">home</NuxtLink></li>
        <li><NuxtLink to="/cats">cats</NuxtLink></li>
        <li><NuxtLink to="/kittens/ruudi">cats</NuxtLink></li>
      </ul>
    </nav>
    <NuxtRouteAnnouncer />
    <NuxtPage />
  </div>
</template>

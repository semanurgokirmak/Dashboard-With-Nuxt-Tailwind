<template>
  <AppConfigProvider>
    <NuxtLoadingIndicator :color="'var(--primary)'" />
    <NuxtRouteAnnouncer />
    <NuxtLayout>
      <NuxtPage
        :transition="{
          name: 'page',
          mode: 'out-in',
        }"
      />
    </NuxtLayout>
    <ClientOnly>
      <Toaster
        theme="light"
        rich-colors
      />
    </ClientOnly>
  </AppConfigProvider>
</template>

<script lang="ts" setup>
// SEO meta tags will be handled by Nuxt automatically
</script>

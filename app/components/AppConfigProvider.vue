<template>
  <ConfigProvider
    :use-id="useIdFunction"
    :dir="dir"
  >
    <Html
      :lang="lang"
      :dir="dir"
    >
      <Head>
      </Head>

      <slot />
    </Html>
  </ConfigProvider>
</template>

<script lang="ts" setup>
import { ConfigProvider } from 'reka-ui'

const useIdFunction = () => Math.random().toString(36).substring(2, 9)

const lang = 'en'
const dir = 'ltr'
</script>

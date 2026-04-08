<script setup>
useHead({
  meta: [
    { name: 'viewport', content: 'width=device-width, initial-scale=1' }
  ],
  link: [
    { rel: 'icon', href: '/MaterialSymbolsLightHomeHealth.png' }
  ],
  htmlAttrs: {
    lang: 'pt-br'
  }
})

</script>

<template>
  <UApp>
    <div class="h-screen w-full flex flex-col overflow-hidden">
      
      <header class="block">
        <HeaderComponent />
      </header>

      <main class="flex-grow flex flex-col justify-center items-center overflow-hidden">
        <NuxtPage />
      </main>

      <footer class="block">
        <FooterComponent />
      </footer>

    </div>
  </UApp>
</template>

<script setup>

useSeoMeta({
  title: 'HomeClinic - Totem de Autoatendimento',
  ogTitle: 'HomeClinic - Autotendimento',
  description: 'Sistema de totem para clínicas.',
  ogDescription: 'Sistema de totem para clínicas.',
})

</script>

<template>
  <div class="w-full flex flex-col items-center justify-between">
    <main class="flex-1 flex flex-col items-center justify-center text-center space-y-8">
      <div class="space-y-2">
        <h1 class="text-5xl font-extrabold tracking-tight">
          Olá! Seja bem-vindo(a).
        </h1>
        <p class="text-2xl text-gray-500">Toque no botão abaixo para começar seu atendimento.</p>
      </div>

      <UButton
        class="text-white px-12 py-8 rounded-full shadow-2xl 
        transform active:scale-95 transition-all"
        to="/selecao-tipo">
          <UIcon name="ph:hand-pointing-bold" class="w-12 h-12" />
        <p class="text-4xl font-bold">INICIAR ATENDIMENTO</p>
      </UButton>
      
    </main>
  </div>
</template>

<style scoped>
/* Estilo para simular um totem (sem scroll e com cursor de toque) */
body {
  overflow: hidden;
  touch-action: manipulation;
}
</style>
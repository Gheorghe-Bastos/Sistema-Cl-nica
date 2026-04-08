<script setup>
// Lógica simples para o relógio do totem
const horaAtual = ref('')
const router = useRouter()

const exibirBotaoVoltar = computed(() => router.path !== '/')

onMounted(() => {
  setInterval(() => {
    horaAtual.value = new Intl.DateTimeFormat('pt-BR', {
      hour: '2-digit',
      minute: '2-digit'
    }).format(new Date())
  }, 1000)
})
</script>

<template>
  <div class="w-full flex flex-col border-b-1 border-neutral-200 items-center justify-between p-8">
    <div class="w-full flex justify-between items-center pb-2">
      <div class="flex items-center gap-2">
        <UButton v-if="exibirBotaoVoltar" variant="subtle" @click="router.back()" color="neutral">
          <UIcon name="tabler:arrow-back-up" size="22" />
        </UButton>
        <div class="flex justify-between items-center">
          <UIcon name="material-symbols-light:home-health" class="bg-primary w-12 h-12 text-neutral-200" />
          <h1 class="text-2xl font-bold">HomeClinic</h1>
        </div>
      </div>
      <div class="text-xl font-medium ">
        <UColorModeSelect />
        {{ horaAtual }}
      </div>

    </div>
  </div>
</template>

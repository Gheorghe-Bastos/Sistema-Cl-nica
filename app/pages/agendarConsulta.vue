<script setup lang="ts">
import type { Label } from '@heroui/react'
import { CalendarDate } from '@internationalized/date'
import type { AuthFormField } from '@nuxt/ui'
import { reactive, ref } from 'vue'

const fields = ref<AuthFormField[]>([
  {
    name: 'nome',
    type: 'text',
    label: 'Nome',
    placeholder: 'Digite seu nome completo'
  },
  {
    name: 'documento',
    type: 'text',
    label: 'CPF',
    placeholder: '000.000.000-00'
  }
])

const state = reactive({
  nome: '',
  documento: ''
})

const dataDaConsulta = ref(false)

const modelValue = shallowRef(new CalendarDate(2026, 1, 10))

function getColorByDate(date: Date) {
  const isWeekend = date.getDay() % 5 == 0
  const isDayMeeting = date.getDay() % 3 == 0

  if (isWeekend) {
    return undefined
  }

  if (isDayMeeting) {
    return 'error'
  }

  return 'success'
}

async function submitInfoConsulta() {
  // Simula uma chamada de API para validar os dados
  await new Promise(resolve => setTimeout(resolve, 1000))

  // Para fins de demonstração, vamos considerar que a validação foi bem-sucedida
  dataDaConsulta.value = true
}

</script>

<template>
  
  <div v-if="dataDaConsulta">
    <UCalendar v-model="modelValue">
      <template #day="{ day }">
        <UChip :show="!!getColorByDate(day.toDate('UTC'))" :color="getColorByDate(day.toDate('UTC'))" size="2xs">
          {{ day.day }}
        </UChip>
      </template>
    </UCalendar>
  </div>
  
  <div v-else="dataDaConsulta">
    <UAuthForm title="Identificação" description="Preencha as informações para prosseguir com o agendamento" :fields="fields"
    @submit="submitInfoConsulta" 
    :state="state" 
    :submit-button="{Label: 'Prosseguir'}"
    class="max-w-md" />
  </div>
</template>
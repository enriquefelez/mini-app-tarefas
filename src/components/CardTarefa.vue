<script setup lang="ts">
import {
  IonItem,
  IonLabel,
  IonButton
} from '@ionic/vue'

interface Tarefa {
  id: number
  texto: string
  feita: boolean
}

const props = defineProps<{ tarefa: Tarefa }>()

const emit = defineEmits<{
  remover: [id: number]
  concluir: [id: number]
}>()
</script>

<template>
  <ion-item>
    <ion-label :style="props.tarefa.feita ? 'text-decoration: line-through' : ''">
      {{ props.tarefa.texto }}
    </ion-label>

    <ion-button fill="clear" @click="emit('concluir', props.tarefa.id)">
      ✔
    </ion-button>

    <ion-button fill="clear" color="danger" @click="emit('remover', props.tarefa.id)">
      🗑
    </ion-button>
  </ion-item>
</template>
<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-back-button default-href="/home"></ion-back-button>
        </ion-buttons>
        <ion-title>Tarefas</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">

      <!-- INPUT -->
      <ion-item>
        <ion-input
          label="Nova tarefa"
          label-placement="floating"
          v-model="novaTarefa"
          placeholder="Ex: Estudar Vue"
          :clear-input="true"
          :error-text="erroTarefa"
          :class="{'ion-invalid ion-touched': erroTarefa}"
        ></ion-input>
      </ion-item>

      <!-- BOTÃO ADICIONAR -->
      <ion-button expand="block" color="primary" @click="adicionarTarefa">
        <ion-icon :icon="addOutline" slot="start" />
        Adicionar
      </ion-button>

      <!-- LISTA VAZIA -->
      <p v-if="tarefas.length === 0" class="ion-text-center ion-padding">
        Nenhuma tarefa cadastrada.
      </p>

      <!-- LISTA -->
      <ion-list v-else>
        <ion-item v-for="(tarefa, index) in tarefas" :key="index">
          
          <ion-icon :icon="checkmarkCircleOutline" slot="start" />

          <ion-label>{{ tarefa }}</ion-label>

          <ion-button
            slot="end"
            fill="clear"
            color="danger"
            @click="removerTarefa(index)"
          >
            <ion-icon :icon="trashOutline" />
          </ion-button>

        </ion-item>
      </ion-list>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonItem,
  IonInput,
  IonButton,
  IonList,
  IonLabel,
  IonButtons,
  IonBackButton,
  IonIcon
} from '@ionic/vue'

import {
  addOutline,
  trashOutline,
  checkmarkCircleOutline
} from 'ionicons/icons'

const novaTarefa = ref('')
const tarefas = ref<string[]>([])

// VALIDAÇÃO
const erroTarefa = computed(() => {
  return !novaTarefa.value.trim() ? 'Campo obrigatório' : ''
})

function adicionarTarefa() {
  if (!novaTarefa.value.trim()) return
  tarefas.value.push(novaTarefa.value)
  novaTarefa.value = ''
}

function removerTarefa(index: number) {
  tarefas.value.splice(index, 1)
}
</script>
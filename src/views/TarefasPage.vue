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
      <ion-item>
        <ion-input
          label="Nova tarefa"
          label-placement="floating"
          v-model="novaTarefa"
          placeholder="Ex: Estudar Vue"
          :clear-input="true"
        ></ion-input>
      </ion-item>

      <ion-button expand="block" color="primary" @click="adicionarNova">
        Adicionar
      </ion-button>

      <ion-item>
        <ion-input
          label="Buscar tarefa"
          label-placement="floating"
          v-model="busca"
          placeholder="Digite para buscar"
        ></ion-input>
      </ion-item>

      <ion-item>
        <ion-label>Filtro</ion-label>
        <select v-model="filtroAtivo">
          <option value="todas">Todas</option>
          <option value="pendentes">Pendentes</option>
          <option value="feitas">Feitas</option>
        </select>
      </ion-item>

      <p class="ion-text-center ion-padding">
        Pendentes: {{ totalPendentes }}
      </p>

      <p v-if="filtradas.length === 0" class="ion-text-center ion-padding">
        Nenhuma tarefa encontrada.
      </p>

      <ion-list v-else>
        <CardTarefa
          v-for="t in filtradas"
          :key="t.id"
          :tarefa="t"
          @remover="remover"
          @concluir="concluir"
        />
      </ion-list>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from 'vue'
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
  IonBackButton
} from '@ionic/vue'

import { useTarefas } from '../composables/useTarefas'
import CardTarefa from '../components/CardTarefa.vue'

const {
  busca,
  filtroAtivo,
  filtradas,
  totalPendentes,
  adicionar,
  remover,
  concluir
} = useTarefas()

const novaTarefa = ref('')

function adicionarNova() {
  adicionar(novaTarefa.value)
  novaTarefa.value = ''
}
</script>
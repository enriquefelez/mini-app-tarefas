<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Mini App de Tarefas</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <h2>Bem-vindo!</h2>
      <p>Organize suas tarefas de forma simples e rápida.</p>

      <ion-button expand="block" router-link="/tarefas">
        Ir para Tarefas
      </ion-button>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonButton
} from '@ionic/vue'
</script>
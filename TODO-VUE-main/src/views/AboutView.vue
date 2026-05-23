<script setup lang="ts">
import { RouterLink } from 'vue-router';
</script>

<template>
  <div style="padding: 2rem; max-width: 600px; margin: 0 auto;">
    <h1 style="color: #42b883;">À Propos</h1>
    <div style="background: white; padding: 24px; border-radius: 12px; margin-top: 16px;">
      <p>TodoVue est une application de gestion des tâches construite avec Vue 3, TypeScript, Pinia et Vue Router.</p>
      <h2 style="color: #42b883; margin-top: 24px;">Fonctionnalités</h2>
      <ul>
        <li>Créer des tâches</li>
        <li>Marquer les tâches comme complétées</li>
        <li>Supprimer des tâches</li>
        <li>Voir les détails d'une tâche</li>
      </ul>
      <h2 style="color: #42b883; margin-top: 24px;">Tech Stack</h2>
      <ul>
        <li>Vue 3 + TypeScript</li>
        <li>Pinia pour la gestion d'état</li>
        <li>Vue Router pour le routage</li>
        <li>Vite pour le bundling</li>
      </ul>
      <RouterLink to="/" style="color: #42b883; margin-top: 20px; display: inline-block;">Retour aux tâches</RouterLink>
    </div>
  </div>
</template>

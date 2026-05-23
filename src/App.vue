<template>
  <v-app theme="dark">
    <v-app-bar color="primary" flat>
      <v-app-bar-nav-icon></v-app-bar-nav-icon>
      <v-app-bar-title class="font-weight-bold">🍳 RecipeHub</v-app-bar-title>
      <v-spacer></v-spacer>
      
      <v-text-field
        v-model="search"
        prepend-inner-icon="mdi-magnify"
        label="Поиск рецептов..."
        variant="solo-filled"
        density="compact"
        hide-details
        class="w-50 mx-4"
        @keyup.enter="filterRecipes"
      ></v-text-field>
    </v-app-bar>

    <v-main>
      <router-view :search="search"></router-view>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue'

const search = ref('')
const filterRecipes = () => {
}
</script>
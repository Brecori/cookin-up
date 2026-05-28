<script setup lang="ts">
import { ref } from "vue";
import Ingredients from "./Ingredients.vue";
import SelectItems from "./SelectItems.vue";

const ingredientes = ref<string[]>([]);

function addIngredient(ingrediente: string) {
  if (!ingredientes.value.includes(ingrediente)) {
    ingredientes.value.push(ingrediente);
  }
}

function removeIngredient(ingrediente: string) {
  ingredientes.value = ingredientes.value.filter((i) => i !== ingrediente);
}
</script>

<template>
  <main class="conteudo-principal">
    <Ingredients :ingredientes="ingredientes" />

    <SelectItems
      @selectIngredient="addIngredient($event)"
      @deselectIngredient="removeIngredient($event)"
    />
  </main>
</template>

<style scoped>
.conteudo-principal {
  padding: 6.5rem 7.5rem;
  border-radius: 3.75rem 3.75rem 0rem 0rem;
  background: var(--creme, #fffaf3);
  color: var(--cinza, #444);

  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 5rem;
}

@media only screen and (max-width: 1300px) {
  .conteudo-principal {
    padding: 5rem 3.75rem;
    gap: 3.5rem;
  }
}

@media only screen and (max-width: 767px) {
  .conteudo-principal {
    padding: 4rem 1.5rem;
    gap: 4rem;
  }
}
</style>

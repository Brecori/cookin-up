<script setup lang="ts">
import { KeepAlive, ref } from "vue";
import Ingredients from "./Ingredients.vue";
import SelectItems from "./SelectItems.vue";
import ShowRecipes from "./ShowRecipes.vue";

type Pages = "ingredients" | "recipes";

const ingredientes = ref<string[]>([]);
const content = ref<Pages>("ingredients");

function addIngredient(ingrediente: string) {
  if (!ingredientes.value.includes(ingrediente)) {
    ingredientes.value.push(ingrediente);
  }
}

function removeIngredient(ingrediente: string) {
  ingredientes.value = ingredientes.value.filter((i) => i !== ingrediente);
}

function changePage(page: Pages) {
  content.value = page;
}
</script>

<template>
  <main class="conteudo-principal">
    <Ingredients :ingredientes="ingredientes" />

    <KeepAlive include="SelectItems">
      <SelectItems
        v-if="content === 'ingredients'"
        @selectIngredient="addIngredient($event)"
        @deselectIngredient="removeIngredient($event)"
        @searchRecipes="changePage('recipes')"
      />

      <ShowRecipes
        v-else-if="content === 'recipes'"
        @editarReceitas="changePage('ingredients')"
        :ingredientes="ingredientes"
      />
    </KeepAlive>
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

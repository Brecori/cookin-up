<script lang="ts">
export default {
  props: {
    texto: { type: String, required: true },
    isActive: Boolean,
  },
};
</script>

<template>
  <span class="tag" :class="{ active: isActive }">
    {{ texto }}
  </span>
</template>

<style scoped>
.tag {
  display: inline-block;
  border-radius: 0.5rem;
  min-width: 4.25rem;
  padding: 0.5rem;
  text-align: center;
  color: var(--cinza);
  background: var(--cinza-claro);
  font-weight: 400;
  transition:
    background 0.3s ease,
    font-weight 0.3s ease,
    color 0.3s ease;
}

.tag.active {
  background: var(--coral);
  color: var(--creme);
  font-weight: 700;
}
</style>

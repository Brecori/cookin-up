<script lang="ts">
import Tag from "./Tag.vue";

export default {
  methods: {
    onClick() {
      this.isSelected = !this.isSelected;

      if (this.isSelected) {
        this.$emit("selectIngredient", this.ingrediente);
      } else {
        this.$emit("deselectIngredient", this.ingrediente);
      }
    },
  },
  components: {
    Tag,
  },
  props: {
    ingrediente: { type: String, required: true },
  },
  data() {
    return {
      isSelected: false,
    };
  },
  emits: ["selectIngredient", "deselectIngredient"],
};
</script>

<template>
  <button class="ingrediente" @click="onClick" :aria-pressed="isSelected">
    <Tag :texto="ingrediente" :is-active="isSelected" />
  </button>
</template>

<style scoped>
.ingrediente {
  cursor: pointer;
}
</style>

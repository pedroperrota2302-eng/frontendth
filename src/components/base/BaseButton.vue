<template>
  <button
    :class="[
      'flex items-center justify-center px-4 py-2 rounded-lg font-semibold transition-all duration-200 text-sm shadow-sm',
      classesDoBotao,
      customClass
    ]"
    @click="$emit('click')"
  >
    <span v-if="$slots.icon" class="mr-2">
      <slot name="icon"></slot>
    </span>

    <slot></slot>
  </button>
</template>

<script setup>
import { computed } from 'vue';

// Definimos o que este botão pode receber
const props = defineProps({
  variant: {
    type: String,
    default: 'primary' // Se não disseres nada, ele será o azul escuro
  },
  customClass: {
    type: String,
    default: ''
  }
});

// Lógica para escolher as cores baseada no Figma
const classesDoBotao = computed(() => {
  switch (props.variant) {
    case 'primary':
      // Azul Escuro (Fundo do TPX)
      return 'bg-blue-900 text-white hover:bg-blue-800';
    
    case 'secondary':
      // Azul Claro (Botão Cancelar/Remover)
      return 'bg-blue-200 text-blue-900 hover:bg-blue-300';
      
    case 'danger':
      // Vermelho (Para ações destrutivas, se precisares)
      return 'bg-red-100 text-red-700 hover:bg-red-200';
      
    default:
      return 'bg-blue-900 text-white';
  }
});
</script>
<template>
  <div class="min-h-screen bg-gray-100 flex flex-col items-center justify-center gap-8 p-10">
    
    <h1 class="text-2xl font-bold text-gray-700">Teste dos Botões TPX</h1>

    <div class="bg-white p-8 rounded-xl shadow-md flex flex-col gap-4 w-80">
      
      <p class="text-gray-500 text-sm mb-2">Estilo: Formulário de Componentes</p>

      <BaseButton variant="primary" class="w-full">
        <template #icon>
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 3v2m6-2v2M9 19v2m6-2v2M5 9H3m2 6H3m18-6h-2m2 6h-2M7 19h10a2 2 0 002-2V7a2 2 0 00-2-2H7a2 2 0 00-2 2v10a2 2 0 002 2zM9 9h6v6H9V9z" />
          </svg>
        </template>
        Adicionar Comp.
      </BaseButton>

      <BaseButton variant="secondary" class="w-full">
        Cancelar
      </BaseButton>
      
    </div>

    <div class="flex gap-4">
      <BaseButton variant="danger">
        <template #icon>
           <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
          </svg>
        </template>
        Remover Item
      </BaseButton>
    </div>

  </div>
</template>

<script setup>
import BaseButton from './components/base/BaseButton.vue';
</script>
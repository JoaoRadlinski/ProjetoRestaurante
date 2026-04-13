<script setup lang="ts">
defineProps<{
  filtroAtual: string
  totalItens: number
  totalDisponiveis: number
  precoMedio: number
}>()

const emit = defineEmits(['mudarFiltro'])
const categorias = ['Todos', 'Lanche', 'Bebida', 'Sobremesa']
</script>

<template>
  <div class="bloco-topo">
    <div class="filtros">
      <button v-for="cat in categorias" :key="cat" :class="['btn-filtro', { ativo: filtroAtual === cat }]"
        @click="emit('mudarFiltro', cat)">
        {{ cat }}
      </button>
    </div>

    <div class="painel-resumo">
      <div class="resumo-card">
        <span class="label">Cadastrados</span>
        <span class="valor">{{ totalItens }}</span>
      </div>
      <div class="resumo-card">
        <span class="label">Disponíveis</span>
        <span class="valor">{{ totalDisponiveis }}</span>
      </div>
      <div class="resumo-card">
        <span class="label">Preço Médio</span>
        <span class="valor">R$ {{ precoMedio.toFixed(2) }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.bloco-topo {
  background-color: #2d2d2d;
  border: 1px solid #3d3d3d;
  border-radius: 8px;
  padding: 15px;
}

.filtros {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

.btn-filtro {
  background-color: #383838;
  color: #b0b0b0;
  border: 1px solid #4a4a4a;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 13px;
  transition: all 0.2s;
}

.btn-filtro:hover {
  background-color: #4a4a4a;
}

.btn-filtro.ativo {
  background-color: #d2d2d2;
  color: #262626;
  border-color: #d2d2d2;
  font-weight: 600;
}

.painel-resumo {
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

.resumo-card {
  flex: 1;
  background-color: #383838;
  padding: 10px;
  border-radius: 4px;
  text-align: center;
}

.label {
  display: block;
  font-size: 11px;
  text-transform: uppercase;
  color: #6a6a6a;
  margin-bottom: 5px;
}

.valor {
  font-size: 18px;
  font-weight: 700;
  color: #d2d2d2;
}
</style>
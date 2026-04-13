<script setup lang="ts">
defineProps<{
  item: {
    imagem: string | undefined;
    nome: string
    preco: number
    categoria: string
    disponivel: boolean
  }
}>()

const emit = defineEmits(['remover', 'editar'])
</script>

<template>
  <div :class="['card-item', { 'indisponivel': !item.disponivel }]">
    <img class="img-card" :src="item.imagem" alt="Foto">
    <div class="card-header">
      <span class="badge-tag">{{ item.categoria }}</span>
      <span v-if="!item.disponivel" class="indisp-text">Indisponível</span>
    </div>

    <div class="card-body">
      <h4 class="item-nome">{{ item.nome }}</h4>
      <p class="item-preco">R$ {{ item.preco.toFixed(2) }}</p>
    </div>

    <div class="card-footer">
      <button class="btn-remover" @click="emit('remover')">Remover</button>
      <button class="btn-editar" @click="emit('editar')">Editar</button>
    </div>
  </div>
</template>

<style scoped>
.card-item {
  background-color: #2d2d2d;
  border: 1px solid #3d3d3d;
  border-radius: 8px;
  padding: 16px;
  display: flex;
  flex-direction: column;
  order: 0;
  justify-content: space-between;
  transition: border-color 0.2s;
}

.card-item:hover {
  border-color: #4a4a4a;
}


.card-item.indisponivel {
  display: flex;
  order: 1;
  opacity: 0.5;
}

.card-item.indisponivel .item-nome {
  text-decoration: line-through;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.badge-tag {
  font-size: 10px;
  text-transform: uppercase;
  background-color: #383838;
  color: #b0b0b0;
  padding: 3px 6px;
  border-radius: 3px;
}

.indisp-text {
  font-size: 11px;
  color: #e74c3c;
  font-weight: 600;
}

.item-nome {
  color: #d2d2d2;
  font-size: 16px;
  margin-bottom: 5px;
}

.item-preco {
  color: #b0b0b0;
  font-size: 14px;
  font-weight: 500;
}

.img-card {
  width: 100%;
  height: 150px;
  object-fit: cover;
  border-radius: 4px;
}

.card-footer {
  margin-top: 15px;
  padding-top: 10px;
  border-top: 1px solid #3d3d3d;
  text-align: right;
}

.btn-remover {
  background: transparent;
  color: #888;
  border: 1px solid #4a4a4a;
  padding: 5px 10px;
  border-radius: 4px;
  font-size: 11px;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-editar {
  background: transparent;
  color: #888;
  border: 1px solid #4a4a4a;
  padding: 5px 10px;
  border-radius: 4px;
  font-size: 11px;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-editar:hover {
  background-color: #d2d2d2;
  color: #262626;
  border-color: #d2d2d2;
}

.btn-remover:hover {
  background-color: #e74c3c;
  color: #ffffff;
  border-color: #e74c3c;
}
</style>
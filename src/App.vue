<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'
import FormularioCardapio from './Componente/FormularioCardapio.vue'
import CardItem from './Componente/CardItem.vue'
import FiltroResumo from './Componente/FiltroResumo.vue'



interface ItemCardapio {
  id: number
  nome: string
  imagem: string  
  preco: number
  categoria: 'Lanche' | 'Bebida' | 'Sobremesa'
  disponivel: boolean
}

const itens = ref<ItemCardapio[]>([])
const filtroAtivo = ref('Todos')
const itemEmEdicao = ref<ItemCardapio | null>(null)

onMounted(() => {
  LocalStorage.carregarItens()

  if (itens.value.length === 0) {
    itens.value = [
      { id: 1, nome: 'X-Burger Clássico', preco: 25.90, imagem: '/images/x-burger.jpg', categoria: 'Lanche', disponivel: true },
    ]
  }
})


const itensFiltrados = computed(() => {
  if (filtroAtivo.value === 'Todos') return [...itens.value]
  return itens.value.filter(item => item.categoria === filtroAtivo.value)
})

const totalDisponiveis = computed(() => {
  return itens.value.filter(item => item.disponivel).length
})

const precoMedioFiltrados = computed(() => {
  const filtrados = itensFiltrados.value
  if (filtrados.length === 0) return 0
  const soma = filtrados.reduce((acc, item) => acc + item.preco, 0)
  return soma / filtrados.length
})


const adicionarNovoItem = (novoItem: Omit<ItemCardapio, 'id'>) => {
  itens.value = [
    ...itens.value,
    { id: Date.now(), ...novoItem }
  ]
}

const iniciarEdicao = (item: ItemCardapio) => {
  itemEmEdicao.value = { ...item }
}

const salvarEdicao = (itemEditado: Omit<ItemCardapio, 'id'>) => {
  if (itemEmEdicao.value && itemEmEdicao.value.id) {
    itens.value = itens.value.map(i => 
      i.id === itemEmEdicao.value!.id ? { ...itemEditado, id: itemEmEdicao.value!.id } : i
    )
    itemEmEdicao.value = null
  }
}

const removerItem = (id: number) => {
  itens.value = itens.value.filter(item => item.id !== id)
}

const LocalStorage = {
  salvarItens: () => {
    try {
      localStorage.setItem('itens', JSON.stringify(itens.value))
    } catch (e) {
      console.error("Erro ao salvar no localStorage (possivelmente excedeu o limite com imagens pesadas)", e)
    }
  },
  carregarItens: () => {
    try {
      const itensSalvos = localStorage.getItem('itens')
      if (itensSalvos) {
        itens.value = JSON.parse(itensSalvos)
      }
    } catch (e) {
      console.error("Erro ao carregar do localStorage", e)
    }
  }
}
watch(itens, () => {
  LocalStorage.salvarItens()
}, { deep: true })

</script>

<template>
  <div class="app-container">
    <header class="main-header">
      <h1>🍔 Menu Maker</h1>
    </header>

    <div class="conteudo-layout">
      <aside class="sidebar">
        <FormularioCardapio :item-para-editar="itemEmEdicao" @adicionar="adicionarNovoItem" @salvar-edicao="salvarEdicao" @cancelar-edicao="itemEmEdicao = null" />
      </aside>

      <main class="main-content">
        <FiltroResumo :filtro-atual="filtroAtivo" :total-itens="itens.length" :total-disponiveis="totalDisponiveis"
          :preco-medio="precoMedioFiltrados" @mudar-filtro="filtroAtivo = $event" />

        <div class="grid-cardapio">
          <CardItem v-for="item in itensFiltrados" :key="item.id" :item="item" @remover="removerItem(item.id)" @editar="iniciarEdicao(item)" />
          <p v-if="itensFiltrados.length === 0" class="sem-itens">
            Nenhum item encontrado nesta categoria.
          </p>
        </div>
      </main>
    </div>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', system-ui, sans-serif;
  background-color: #262626;
  color: #d2d2d2;
}

.app-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.main-header {
  text-align: center;
  margin-bottom: 30px;
}

.main-header h1 {
  color: #d2d2d2;
  font-size: 28px;
  letter-spacing: 1px;
}

.conteudo-layout {
  display: flex;
  gap: 30px;
}

.sidebar {
  flex: 1;
  max-width: 320px;
}

.main-content {
  flex: 3;
}

.grid-cardapio {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.sem-itens {
  grid-column: 1 / -1;
  text-align: center;
  color: #6a6a6a;
  padding: 40px;
}

@media (max-width: 768px) {
  .conteudo-layout {
    flex-direction: column;
  }

  .sidebar {
    max-width: 100%;
  }
}
</style>
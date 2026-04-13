<script setup lang="ts">
import { ref, watch } from 'vue'

const props = defineProps<{
  itemParaEditar?: {
    id?: number;
    nome: string;
    preco: number;
    categoria: 'Lanche' | 'Bebida' | 'Sobremesa';
    disponivel: boolean;
    imagem: string;
  } | null
}>()

const emit = defineEmits(['adicionar', 'salvar-edicao', 'cancelar-edicao'])

const nome = ref('')
const preco = ref<number | null>(null)
const categoria = ref<'Lanche' | 'Bebida' | 'Sobremesa'>('Lanche')
const disponivel = ref(true)
const imagem = ref('')
const fileInput = ref<HTMLInputElement | null>(null)

const mensagem = ref('')
const tipoMensagem = ref<'sucesso' | 'erro'>('sucesso')

const mostrarMensagem = (msg: string, tipo: 'sucesso' | 'erro') => {
  mensagem.value = msg
  tipoMensagem.value = tipo
  setTimeout(() => {
    mensagem.value = ''
  }, 4000)
}

const handleImageUpload = (event: Event) => {
  const target = event.target as HTMLInputElement;
  if (target.files && target.files[0]) {
    const file = target.files[0];
    const reader = new FileReader();
    reader.onload = (e) => {
      if (e.target?.result) {
        imagem.value = e.target.result as string;
      }
    };
    reader.readAsDataURL(file);
  }
}

watch(() => props.itemParaEditar, (novoItem) => {
  if (novoItem) {
    nome.value = novoItem.nome
    preco.value = novoItem.preco
    categoria.value = novoItem.categoria
    disponivel.value = novoItem.disponivel
    imagem.value = novoItem.imagem
  } else {
    limparFormulario()
  }
}, { deep: true })

const submeterFormulario = () => {
  if (!nome.value) {
    mostrarMensagem('O nome do item é obrigatório.', 'erro')
    return
  }
  if (preco.value === null || preco.value < 0) {
    mostrarMensagem('Insira um preço válido maior ou igual a zero.', 'erro')
    return
  }

  const payload = {
    nome: nome.value,
    preco: preco.value,
    categoria: categoria.value,
    imagem: imagem.value,
    disponivel: disponivel.value
  }

  if (props.itemParaEditar) {
    emit('salvar-edicao', payload)
    mostrarMensagem('Item atualizado com sucesso!', 'sucesso')
  } else {
    emit('adicionar', payload)
    mostrarMensagem('Item cadastrado com sucesso!', 'sucesso')
  }

  setTimeout(() => {
    limparFormulario()
  }, 100)
}

const limparFormulario = () => {
  nome.value = ''
  preco.value = null
  categoria.value = 'Lanche'
  disponivel.value = true
  imagem.value = ''
  if (fileInput.value) fileInput.value.value = ''
}
</script>

<template>
  <div class="box-formulario">
    <h3>{{ itemParaEditar ? 'Editar Item' : 'Cadastrar Item' }}</h3>
    
    <div v-if="mensagem" :class="['alerta', tipoMensagem === 'sucesso' ? 'alerta-sucesso' : 'alerta-erro']">
      {{ mensagem }}
    </div>

    <form @submit.prevent="submeterFormulario">
      <div class="campo">
        <label>Nome do Item</label>
        <input v-model="nome" type="text" placeholder="Ex: X-Salada" />
      </div>

      <div class="campo">
        <label>Preço (R$)</label>
        <input v-model.number="preco" type="number" placeholder="0.00" max="5000" min="0" />
      </div>

      <div class="campo">
        <label>Imagem</label>
        <input ref="fileInput" type="file" accept=".jpg, .jpeg, .png, .gif" @change="handleImageUpload" />
      </div>

      <div class="campo">
        <label>Categoria</label>
        <select v-model="categoria">
          <option value="Lanche">Lanche</option>
          <option value="Bebida">Bebida</option>
          <option value="Sobremesa">Sobremesa</option>
        </select>
      </div>

      <div class="campo-checkbox">
        <input id="disp" v-model="disponivel" type="checkbox" />
        <label for="disp">Item Disponível</label>
      </div>

      <div class="acoes-form">
        <button type="submit" class="btn-cadastrar">{{ itemParaEditar ? 'Salvar Alterações' : 'Cadastrar Item' }}</button>
        <button type="button" v-if="itemParaEditar" class="btn-cancelar" @click="emit('cancelar-edicao')">Cancelar</button>
      </div>
    </form>
  </div>
</template>

<style scoped>
.box-formulario {
  background-color: #2d2d2d;
  border: 1px solid #3d3d3d;
  border-radius: 8px;
  padding: 20px;
}

h3 {
  color: #d2d2d2;
  margin-bottom: 15px;
  font-size: 18px;
}

.alerta {
  padding: 10px;
  border-radius: 4px;
  margin-bottom: 15px;
  font-size: 14px;
  font-weight: 500;
  text-align: center;
  transition: all 0.3s ease;
}

.alerta-sucesso {
  background-color: rgba(46, 204, 113, 0.15);
  color: #2ecc71;
  border: 1px solid rgba(46, 204, 113, 0.3);
}

.alerta-erro {
  background-color: rgba(231, 76, 60, 0.15);
  color: #e74c3c;
  border: 1px solid rgba(231, 76, 60, 0.3);
}

.campo {
  margin-bottom: 15px;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

label {
  font-size: 13px;
  color: #b0b0b0;
}

input[type="text"],
input[type="number"],
input[type="file"],
select {
  background-color: #383838;
  border: 1px solid #4a4a4a;
  border-radius: 4px;
  padding: 10px;
  color: #d2d2d2;
  outline: none;
}

input:focus,
select:focus {
  border-color: #d2d2d2;
}

.campo-checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
}

.btn-cadastrar {
  width: 100%;
  background-color: #d2d2d2;
  color: #262626;
  border: none;
  padding: 12px;
  border-radius: 4px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.2s;
}

.btn-cadastrar:hover {
  background-color: #b0b0b0;
}

.acoes-form {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.btn-cancelar {
  width: 100%;
  background-color: transparent;
  color: #b0b0b0;
  border: 1px solid #4a4a4a;
  padding: 12px;
  border-radius: 4px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-cancelar:hover {
  background-color: #383838;
  color: #d2d2d2;
}
</style>
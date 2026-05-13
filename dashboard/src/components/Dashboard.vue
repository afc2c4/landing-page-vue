<script setup>
import {ref} from 'vue'

const novoCliente =  ref('')
const clientes = ref([])

const adicionarCliente = () => {
  if (novoCliente.value.trim() === '') {
    alert('Por favor, digite o nome válido!')
    return
  }
  const ClienteEstruturado = {
    id: Date.now(),
    nome: novoCliente.value
  }

  clientes.value.push(ClienteEstruturado)

    novoCliente.value = '';
}

const removerCliente = (idAlvo) => {
  clientes.value = clientes.value.filter(cliente => cliente.id !== idAlvo)
}


</script>

<template>
    <main class="container">
        <h2>Gerenciamento de Clientes</h2>

        <div class="area-cadastro">
            <input v-model="novoCliente"
            @keyup.enter="adicionarCliente"
            placeholder="Digite o nome do cliente" />
            <button @click="adicionarCliente">Cadastrar</button>
        </div>

        <hr />

        <ul>
            <li v-for="cliente in clientes" :key="cliente.id">
                {{ cliente.nome }}
                <button @click="removerCliente(cliente.id)">Excluir</button>
            </li>
        </ul>

    </main>


</template>

<style scoped>
    .container {
        max-width: 450px;
        margin: 50px auto;
        font-family: sans-serif;
    }

    .area-cadastro {
        display: flex;
        gap: 10px;
        margin-bottom: 20px;
    }

    .area-cadastro input {
        flex-grow: 1;
        padding: 8px;
    }

    .item-lista {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 8px 0;
        border-bottom: 1px solid #eee;
    }

    ul{
        list-style: none;
        padding: 0;
    }
</style>
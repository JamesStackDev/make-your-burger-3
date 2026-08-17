<template>
  <div>
    <Message :msg="msg" v-show="msg" />
    <div>
      <form id="burger-form" @submit="createBurger">
        <div class="input-container">
          <label for="nome">Nome do cliente:</label>
          <input type="text" name="name" id="nome" v-model="nome" placeholder="Digite o seu nome" />
        </div>
        <div class="input-container">
          <label for="pao">Escolha o pão:</label>
          <select name="pao" id="pao" v-model="pao">
            <option value="">Selecione o seu pão</option>
            <option v-for="pao in paes" :key="pao.id" :value="pao.tipo">{{ pao.tipo }}</option>
          </select>
        </div>
        <div class="input-container">
          <label for="carne">Escolha a carne do seu burger:</label>
          <select name="carne" id="carne" v-model="carne">
            <option value="">Selecione a sua carne</option>
            <option value="maminha">Maminha</option>
          </select>
        </div>
        <div id="opcionais-container" class="input-container">
          <label id="opcionais-title" for="opcionais">Escolha os opcionais do seu burger:</label>
          <div class="checkbox-container" v-for="opcional in opcionaisdata" :key="opcional.id">
            <input type="checkbox" name="opcionais" v-model="opcionais" :value="opcional.tipo" />
            <span>{{ opcional.tipo }}</span>
          </div>
        </div>
        <div class="input-container">
          <input type="submit" class="submit-btn" value="Criar meu Burger" />
        </div>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref } from 'vue';
import Message from './Message.vue';

const paes = ref(null);
const carnes = ref(null);
const opcionaisdata = ref(null);

const pao = ref<string | null>(null);
const nome = ref<string | null>(null);
const carne = ref<string | null>(null);
const opcionais = ref<string[]>([]);
const msg = ref<string | null>(null);



async function getIngredientes() {
  const req = await fetch("http://localhost:3000/ingredientes");
  const data = await req.json();

  paes.value = data.paes;
  carnes.value = data.carnes;
  opcionaisdata.value = data.opcionais;
}

async function createBurger(e: Event) {

  e.preventDefault();

  const data = {
    nome: nome.value,
    carne: carne.value,
    pao: pao.value,
    opcionais: Array.from(opcionais.value),
    status: "Solicitado"
  }

  const dataJson = JSON.stringify(data);

  const req = await fetch("http://localhost:3000/burgers", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: dataJson,
  });

  const res = await req.json();

  msg.value = `Pedido Número ${res.id} Realizado com Sucesso`

  setTimeout(() => msg.value = "", 3000)

  nome.value = "";
  carne.value = "";
  pao.value = "";
  opcionais.value = [];
}

onMounted(() => {
  getIngredientes();
})

</script>

<style scoped>
#burger-form {
  max-width: 400px;
  margin: 0 auto;
}

.input-container {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

label {
  font-weight: bold;
  margin-bottom: 15px;
  color: #222;
  padding: 5px 10px;
  border-left: 4px solid #fcba03;
}

input,
select {
  padding: 5px 10px;
  widows: 300px;
}

#opcionais-container {
  flex-direction: row;
  flex-wrap: wrap;
}

#opcioanis-title {
  width: 100%;
}

.checkbox-container {
  display: flex;
  align-items: flex-start;
  width: 50%;
  margin-bottom: 20px;
}

.checkbox-container span,
.checkbox-container input {
  width: auto;
}

.checkbox-container span {
  margin-left: 6px;
  font-weight: bold;
}

.submit-btn {
  background-color: #222;
  color: #fcba03;
  font-weight: bold;
  border: 2px solid #222;
  padding: 10px;
  font-size: 16px;
  margin: 0 auto;
  cursor: pointer;
  transition: 0.5s;
}

.submit-btn:hover {
  background-color: transparent;
  color: #222;
}
</style>
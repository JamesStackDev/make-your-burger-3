<template>
  <div id="burger-table">
    <Message :msg="msg" v-show="msg" />
    <div>
      <div id="burger-table-heading">
        <div class="order-id">#:</div>
        <div>Cliente:</div>
        <div>Pão:</div>
        <div>Carne:</div>
        <div>Opcionais:</div>
        <div>Ações</div>
      </div>
    </div>
    <div id="burger-table-rows">
      <div class="burger-table-row" v-for="burger in burgers" :key="burger.id">
        <div class="order-number">{{ burger.id }}</div>
        <div>{{ burger.nome }}</div>
        <div>{{ burger.pao }}</div>
        <div>{{ burger.carne }}</div>
        <div>
          <ul>
            <li v-for="(opcional, index) in burger.opcionais" :key="index">
              {{ opcional }}
            </li>
          </ul>
        </div>
        <div>
          <select
            name="status"
            class="status"
            @change="updatedBurger($event, burger.id)"
          >
            <option value="">Selecione</option>
            <option
              v-for="s in status"
              :key="s.id"
              :value="s.tipo"
              :selected="burger.status == s.tipo"
            >
              {{ s.tipo }}
            </option>
          </select>
          <button class="delete-btn" @click="deleteBurger(burger.id)">
            Cancelar
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import Message from './Message.vue';
import { ref, onMounted } from 'vue';

  interface Burger {
    id: number,
    nome: string,
    pao: string,
    carne: string,
    opcionais: string[]
    status: string,
  }

  interface Status {
    id: number,
    tipo: string
  }

  const burgers = ref<Burger[]>([])
  const status = ref<Status[]>([])
  const msg = ref<string | null>(null)

    async function getPedidos() {
      const req = await fetch("http://localhost:3000/burgers");

      const data = await req.json();

      burgers.value = data;

      console.log(burgers.value);

      getStatus();
    }

    async function getStatus() {
      const req = await fetch("http://localhost:3000/status");

      const data = await req.json();

      status.value = data;

      console.log(data);
    }

    async function deleteBurger(id: number) {
      const req = await fetch(`http://localhost:3000/burgers/${id}`, {
        method: "DELETE",
      });

      const res = await req.json();

      msg.value = `Pedido número ${res.id} foi removido com sucesso!`;

      setTimeout(() => msg.value = "", 3000);

      getPedidos();
    }

    async function updatedBurger(event: Event, id: number) {
      const target = event.target as HTMLSelectElement
      const option = target.value;

      const dataJson = JSON.stringify({ status: option });

      const req = await fetch(`http://localhost:3000/burgers/${id}`, {
        method: "PATCH",
        headers: { "Content-type": "application/json" },
        body: dataJson,
      });

      const res = await req.json();

      msg.value = `O pedido número ${res.id} foi atualizadao para ${res.status}`;

      setTimeout(() => msg.value = "", 3000);

      console.log(res);
    }
  
    onMounted(() => {
      getPedidos();
    })
</script>

<style scoped>
#burger-table {
  max-width: 1200px;
  margin: 0 auto;
}

#burger-table-heading,
#burger-table-rows,
.burger-table-row {
  display: flex;
  flex-wrap: wrap;
}

#burger-table-heading {
  font-weight: bold;
  padding: 12px;
  border-bottom: 3px solid #333;
}

#burger-table-heading div,
.burger-table-row div {
  width: 19%;
}

.burger-table-row {
  width: 100%;
  padding: 12px;
  border-bottom: 1px solid #ccc;
}

#burger-table-heading .order-id,
.burger-table-row .order-number {
  width: 5%;
}

select {
  padding: 12px 6px;
  margin-right: 12px;
}

.delete-btn {
  background-color: #222;
  color: #fcba03;
  font-weight: bold;
  padding: 10px;
  font-size: 16px;
  margin: 0 auto;
  cursor: pointer;
  transition: 0.5s;
}

.delete-btn:hover {
  background-color: transparent;
  color: #222;
}
</style>
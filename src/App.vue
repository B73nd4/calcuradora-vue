<script setup>
import { reactive } from "vue";

const estado = reactive({
  numero1:0,
  numero2: 0,
  resultado:0,
  operador:'+',
})

function calcular() {
  if (estado.operador === '+') {
    estado.resultado = estado.numero1 + estado.numero2
  } else if (estado.operador === '-')   {
    estado.resultado = estado.numero1 - estado.numero2
  } else if (estado.operador ==='*') {
    estado.resultado = estado.numero1 * estado.numero2
  } else if (estado.operador === '/') {
    estado.resultado = estado.numero1 / estado.numero2
  }
}
</script>


<template>
<div class="container text-center">
  <h1 class="pt-5">Calculadora Aritmética:</h1>

  <form class="d-flex flex-column align-items-center gap-2">
      <input type="number" class="form-control w-25" @input="evento => {estado.numero1 = Number(evento.target.value); calcular()}">
      <select class="form-select select-w" @change="evento => { estado.operador = evento.target.value; calcular()}">
        <option value="+">+</option>
        <option value="-">-</option>
        <option value="*">*</option>
        <option value="/">/</option>
      </select>
      <input type="number" class="form-control w-25" @input="evento => {estado.numero2 = Number(evento.target.value); calcular()}">
    <p class="h5 fst-italic">O resultado é: {{ estado.resultado }}</p>
  </form>
</div>
</template>

<style scoped>
  .select-w{
    width: 100px;
  }
</style>

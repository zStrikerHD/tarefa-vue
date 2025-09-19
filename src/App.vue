<script setup>
import { reactive } from 'vue';
import Cabecalho from './components/Cabecalho.vue';
import Calculadora from './components/Calculadora.vue';
import Resultado from './components/Resultado.vue';

  const numero = reactive ({
    filtro: 'escolha',
    numero1: 0,
    numero2: 0,
  })

  function armazenaNumero1(event){
    numero.numero1 = Number(event.target.value)
  }

  function armazenaNumero2(event){
    numero.numero2 = Number(event.target.value)
  }

  const resultado = () => {
    const {filtro} = numero;

    switch (filtro) {
      case 'dividir':
        return numero.numero2 !== 0 ? numero.numero1 / numero.numero2 : 'Erro divisão por 0'
      case 'multiplicar':
        return numero.numero1 * numero.numero2
      case 'subtrair':
        return numero.numero1 - numero.numero2
      case 'somar':
        return numero.numero1 + numero.numero2
      default:
        return 0;
    }
  }
</script>

<template>
  <div class="container py-5">
    <Cabecalho />
    <Calculadora :trocar="evento => numero.filtro = evento.target.value" :primeiro-numero="armazenaNumero1" :segundo-numero="armazenaNumero2"/>
    <Resultado :valor="resultado()" />
  </div>
</template>

<style scoped>
.container {
  max-width: 790px;
}

header h1 {
  color: #0d6efd;
}

form {
  transition: all 0.3s;
}

form:hover {
  transform: scale(1.02);
}

h2 span {
  font-size: 2rem;
}
</style>

<script setup>
    const props = defineProps(['primeiroNumero', 'segundoNumero', 'trocar'])
</script>

<template>
    <form class="bg-light p-4 rounded shadow-sm">
      <div class="row g-3 align-items-center">
        <div class="col-md">
          <input type="number" @change="props.primeiroNumero" placeholder="Digite o primeiro numero" class="form-control" required>
        </div>
        <div class="col-md">
          <input type="number" @change="props.segundoNumero" placeholder="Digite o segundo numero" class="form-control" required>
        </div>
        <div class="col-md">
          <select @change="props.trocar" class="form-select form-select-lg">
            <option value="escolha">Escolha a Operação</option>
            <option value="dividir">Dividir /</option>
            <option value="multiplicar">Multiplicar *</option>
            <option value="subtrair">Subtrair -</option>
            <option value="somar">Somar +</option>
          </select>
        </div>
      </div>
    </form>
</template>
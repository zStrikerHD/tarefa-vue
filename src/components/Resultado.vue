<script setup>
    const props = defineProps (['valor'])
</script>

<template>
    <div class="text-center mt-4">
        <h2 class="display-5">
            Resultado: 
            <span class="text-primary fw-bold">{{ props.valor }}</span>
        </h2>
    </div>
</template>
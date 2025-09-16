<script setup>

const emit = defineEmits(['prev', 'next'])

defineProps(['inicio', 'fin', 'maxLargo'])

</script>

<template>
    <div class="btn-group" role="group" aria-label="Basic example">
        <button 
            @click="emit('prev')" 
            type="button" 
            class="btn btn-outline-primary"
            :disabled="inicio === 0"
            >Previus{{ inicio }}</button>

        <button 
            @click="emit('next')" 
            type="button" 
            class="btn btn-outline-primary"
            :disabled="fin >= maxLargo"
            >Next{{ fin }}</button>
    </div>
</template>
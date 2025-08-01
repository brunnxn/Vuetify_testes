<template>
<v-btn>Teste 1</v-btn>
<v-btn>Teste 2</v-btn>
<v-btn>Teste 3</v-btn>
</template>

<script setup>
    import {useRouter} from  'vue-router'
    const router = useRouter()

    function editItem(item){
        router.push(`/editcam
        pi/${item.id}`)
    }
</script>
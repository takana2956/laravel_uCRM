<script setup>
import GuestComponent from '@/Layouts/GuestLayout.vue'
import Label from '@/Components/InputLabel.vue'
import Input from '@/Components/TextInput.vue'


const emitTest = e =>console.log(e)
</script>

<template>
<GuestComponent>
    <Label value="件名">タイトル</Label>
    <Input 
    modelValue="初期値"
    @update:modelValue="emitTest"
    ></Input>
</GuestComponent>
</template>
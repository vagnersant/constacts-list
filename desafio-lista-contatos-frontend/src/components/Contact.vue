<script>
    export default {
        name: 'Contact',
        props: {
            contact: {
                type: Object,
                required: true
            }
        }
    }
</script>

<template>
    <img :src="contact.photo" alt="contact.name" />
    <p>{{ contact.name }}</p>
    <p>{{ contact.email }}</p>  
</template>

<style scoped>
    img {
        width: 50px;
        height: 50px;
        border-radius: 50%;
        margin-right: 10px;
    }

</style>
<template lang="pug">
.header
    .icon
        h1 IDKNPI
    .title
        h1 IDK News Paper Info
    .date
        h2 {{ date }}
</template>

<script setup lang="ts">
import moment from "moment";

const date = ref(moment().format("MMMM Do YYYY")); // September 9th 2025, 7:46:56 pm);
console.log(date);
</script>

<style scoped>
.header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem;
  border-bottom: solid 1px;
  margin: 0px 30px 30px 20px;
}
</style>

<template>
  <div class="block">Click me</div>
</template>

<script>
export default {
  name: "Block",
  data() {
    return {};
  },
    mounted() {
console.log("We mount!")
},
unmounted() {
    console.log("omo, we don unmount!")

  },
};
</script>

<style>
.block {
  width: 300px;
  height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  background-color: #1ca467;
  margin: 20px auto;
  border-radius: 10px;
  cursor: pointer;
}

.block:hover {
  background-color: #0cc267;
}
</style>

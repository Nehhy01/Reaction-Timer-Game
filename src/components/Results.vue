<template>
    <p>Reaction Time - <b>{{ reactionTime }}</b> seconds</p>
    <h1 class="Remark">{{ remark }}</h1>
</template>

<script>
export default {
  name: "ComponentName",
  props: ["remark", "reactionTime"],
  data() {
    return {}; 
  },
};
</script>

<style></style>

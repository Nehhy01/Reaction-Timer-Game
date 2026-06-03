<template>
    <p>Reaction Time - <span>{{ reactionTime }}</span> ms</p>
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

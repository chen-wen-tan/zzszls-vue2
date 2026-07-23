<template>
  <div class="engine-container text-center">
    <div>
      <img
        class="bloc k"
        width="547"
        height="424"
        src="@/assets/images/engine.png"
        alt=""
      />
    </div>
    <div>
      <img
        class="bloc k"
        width="960"
        height="362"
        src="@/assets/images/light.png"
        alt=""
      />
    </div>
  </div>
</template>

<script setup name="engine">
</script>

<style scoped lang="scss">
.engine-container {
  margin-bottom: -19px;
  position: absolute;
  bottom: -19px;
  left: calc(50% - 480px);
  div {
    &:nth-child(1) {
      position: relative;
      margin-bottom: -197px;
      z-index: 2;
    }
    &:nth-child(2) {
      z-index: 1;
    }
  }
}
</style>

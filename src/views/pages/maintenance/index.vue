<template>
  <div>
    <ul>
      <li>
        <top></top>
      </li>
      <li class="mt10">
        <bottom></bottom>
      </li>
    </ul>
  </div>
</template>

<script>
import top from "./top.vue";
import bottom from "./bottom.vue";
export default {
  components: {
    top,
    bottom,
  },
};
</script>
<style lang="scss" scoped>
.app-container {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: -webkit-fill-available;
}
::v-deep {
  .el-dialog {
    width: 798px;
    height: 398px;
    background: url("../../../assets/images/maintenance/dialog-bg.png");
    .el-input__inner {
      box-shadow: 0 0 0 0px var(--el-input-border-color, var(--el-border-color))
        inset;
      background-image: url("../../../assets/images/offlineSimulation/form-item-bg.png");
      width: 152px;
      height: 34px;
    }
    .form-item-small {
      .el-input__inner {
        background: url("../../../assets/images/maintenance/form-item-small-bg.png")
          no-repeat;
        width: 122px;
      }
    }
    .el-textarea__inner {
      background: url("../../../assets/images/maintenance/form-item-large-bg.png")
        no-repeat;
      background-size: 100% 100%;
      border: none;
      height: 74px;
      color: white;
    }
  }
}
li {
  padding: 31px 30px 20px 21px;
  max-width: 1761px;
  height: 418px;
  background: url("../../../assets/images/maintenance/maintenance-table-bg-1.png");
  &:nth-of-type(2) {
    height: 428px;
    background: url("../../../assets/images/maintenance/maintenance-table-bg-2.png");
  }
}
</style>

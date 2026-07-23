<template>
  <div class="fullscreen-container" v-if="visible">
    <div class="flex-center-between">
      <div>
        <img
          width="24"
          height="24"
          :src="require(`../../../assets/images/${icon}`)"
          alt=""
          style="vertical-align: top"
        />
        <span :style="{ marginLeft: 3 + 'px' }">{{ title }}</span>
      </div>
      <i class="el-icon-close pointer" @click="handleClose"></i>
    </div>
    <div ref="chart"></div>
  </div>
</template>
<script>
import * as echarts from "echarts";
import { EventBus } from "./EventBus";
export default {
  name: "chart",
  data() {
    return {
      visible: false,
      title: "",
      icon: "",
      chart: null,
    };
  },
  created() {
    window.onresize = () => {
      // this.chart.resize();
    };
    EventBus.$on("data-event", (title, icon, data) => {
      console.log(title, icon, data);
      this.visible = true;
      this.$nextTick(() => {
        this.title = title;
        this.icon = icon;
        this.setChart(data);
      });
    });
  },
  methods: {
    handleClose() {
      this.visible = false;
    },
    setChart(data) {
      if (this.chart) {
        this.chart.dispose(); //销毁
      }
      this.chart = echarts.init(this.$refs.chart, "macarons", {
        width: 1721,
        height: 813,
      });
      this.chart.setOption(data);
    },
  },
};
</script>
<style lang="scss" scoped>
.fullscreen-container {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  padding: 20px;
  background: rgba(4, 15, 68, 1);
  z-index: 111;
}
</style>

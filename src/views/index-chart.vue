<template>
  <div style="z-index: 101; position: relative">
    <div class="flex-center-between" v-if="title">
      <div>
        <span>
          <img
            width="24"
            height="24"
            :src="require(`../assets/images/${icon}`)"
            alt=""
            style="vertical-align: top"
          />
          <span :style="{ marginLeft: 3 + 'px' }">{{ title }}</span>
        </span>
      </div>
      <slot name="select" v-if="$slots.select"></slot>
      <i
        v-else
        class="el-icon-full-screen pointer"
        @click="handleFullScreen"
      ></i>
    </div>
    <div
      ref="chart"
      :style="{
        width: width,
        height: height,
      }"
    ></div>
  </div>
</template>
<script>
import * as echarts from "echarts";
import { EventBus } from "./pages/components/EventBus";
export default {
  name: "index-chart",
  data() {
    return {
      myChart: null,
      chartData: {},
    };
  },
  props: {
    data: {
      type: Object,
      require: true,
    },
    width: {
      type: Number,
      require: true,
    },
    height: {
      type: Number,
      require: true,
    },
    icon: {
      type: String,
      require: true,
    },
    title: {
      type: String,
      require: true,
    },
  },
  mounted() {
    this.init();
  },
  methods: {
    handleFullScreen() {
      EventBus.$emit("data-event", this.title, this.icon, this.chartData);
    },
    init() {
      this.myChart = echarts.init(this.$refs.chart, "macarons", {
        width: this.width,
        height: this.height,
      });
    },
    setChart(data) {
      if (
        this.myChart != null &&
        this.myChart != "" &&
        this.myChart != undefined
      ) {
        this.myChart.dispose(); //销毁
      }
      this.myChart = echarts.init(this.$refs.chart, "macarons", {
        width: this.width,
        height: this.height,
      });
      this.myChart.setOption(data);
      this.chartData = data;
    },
    resize(data) {
      console.log(data.width);
      if (this.myChart) {
        this.myChart.resize({
          width: data.width,
          height: data.height,
        });
      }
    },
  },
};
// const { proxy } = getCurrentInstance();
// const props = defineProps({
//   data: {
//     type: Object,
//     require: true,
//   },
//   width: {
//     type: Number,
//     require: true,
//   },
//   height: {
//     type: Number,
//     require: true,
//   },
//   icon: {
//     type: String,
//     require: true,
//   },
//   title: {
//     type: String,
//     require: true,
//   },
// });
// console.log(props.width);
// const chartWidth = ref();
// const getWidth = (value) => {
//   return proxy.$refs.chart.clientWidth + "px";
// };
// const getAssetsFile = (url) => {
//   const path = `../assets/images/${url}`;
//   return new URL(path, import.meta.url).href;

//   //或者
//   /*
//   const modules = import.meta.glob("../assets/images/home/*");
//   return modules[path].default;
// */
// };
// const chart = ref(null);

// onMounted(() => {
//   init();
// });

// function init() {
//   chart.value = echarts.init(proxy.$refs.chart, "macarons", {
//     width: props.width,
//     height: props.height,
//   });
// }

// function setChart(data) {
//   if (chart.value) {
//     chart.value.dispose(); //销毁
//   }
//   chart.value = echarts.init(proxy.$refs.chart, "macarons", {
//     width: props.width,
//     height: props.height,
//   });
//   chart.value.setOption(data);
// }

// defineExpose({
//   setChart,
// });
</script>
<style lang="scss" scoped>
::v-deep {
  .el-form--inline .el-form-item {
    margin-right: 40px;
  }
  .el-form-item__label {
    padding: 0;
  }
  .el-input__inner {
    width: 108px;
    height: 28px;
    box-shadow: 0 0 0 1px #88b6ff inset !important;
    border: 1px solid #88b6ff;
    background: rgba(0, 0, 0, 0.3);
  }
}
</style>

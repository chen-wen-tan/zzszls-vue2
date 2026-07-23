<template>
  <div class="app-container">
    <el-form class="form" :model="form" :inline="true">
      <el-form-item label="材料">
        <div class="flex">
          <el-select v-model="form.value" placeholder="请选择材料">
            <el-option value="1" label="1"></el-option>
          </el-select>
          <span class="btn ml20">选择材料</span>
          <span class="btn ml10">新增材料</span>
        </div>
      </el-form-item>
      <el-form-item label="热源">
        <el-input v-model="form.name" placeholder="请选择热源" />
      </el-form-item>
      <el-form-item label="初始温度">
        <el-select
          style="width: 152px"
          v-model="form.value"
          placeholder="请选择初始温度"
        >
          <el-option value="1" label="1"></el-option>
        </el-select>
      </el-form-item>
      <el-form-item label="模量">
        <el-input v-model="form.value" placeholder="请输入模量" />
      </el-form-item>
      <el-form-item label="热导率">
        <el-input v-model="form.value" placeholder="请输入热导率" />
      </el-form-item>
      <el-form-item label="比热容">
        <el-input v-model="form.value" placeholder="请输入比热容" />
      </el-form-item>
      <el-form-item label="密度">
        <el-input v-model="form.value" placeholder="请输入密度" />
      </el-form-item>
      <el-form-item label="不平衡力">
        <el-input v-model="form.value" placeholder="请输入不平衡力" />
      </el-form-item>
      <el-form-item label="切削力">
        <el-input v-model="form.value" placeholder="请输入切削力" />
      </el-form-item>
      <el-form-item label="">
        <div class="flex">
          <span class="btn">开始仿真</span>
          <span class="btn ml10">数据导入</span>
        </div>
      </el-form-item>
    </el-form>
    <div class="chart-container white">
      <index-chart
        class="chart"
        :data="null"
        :width="428"
        :height="320"
        :icon="'onlineDynamicSimulation/chart-icon-1.png'"
        :title="'温度变化曲线'"
      >
        <template #select>
          <el-select
            size="small"
            style="width: 108px"
            placeholder="请选择年月"
            v-model="form.name"
          >
            <el-option label="1" value="1">1</el-option>
            <el-option label="2" value="2">2</el-option>
          </el-select>
        </template>
      </index-chart>
      <index-chart
        class="chart"
        :data="null"
        :width="428"
        :height="320"
        :icon="'onlineDynamicSimulation/chart-icon-2.png'"
        :title="'振动位移变化曲线'"
      >
        <template #select>
          <el-select
            size="small"
            style="width: 108px"
            placeholder="请选择年月"
            v-model="form.name"
          >
            <el-option label="1" value="1">1</el-option>
            <el-option label="2" value="2">2</el-option>
          </el-select>
        </template>
      </index-chart>
      <index-chart
        class="chart"
        :data="null"
        :width="428"
        :height="320"
        :icon="'onlineDynamicSimulation/chart-icon-3.png'"
        :title="'转速变化曲线'"
      >
        <template #select>
          <el-select
            size="small"
            style="width: 108px"
            placeholder="请选择年月"
            v-model="form.name"
          >
            <el-option label="1" value="1">1</el-option>
            <el-option label="2" value="2">2</el-option>
          </el-select>
        </template>
      </index-chart>
      <index-chart
        class="chart"
        :data="null"
        :width="428"
        :height="320"
        :icon="'onlineDynamicSimulation/chart-icon-4.png'"
        :title="'实验数据对比分析'"
      >
      </index-chart>
    </div>
  </div>
</template>

<script>
import * as echarts from "echarts";
import indexChart from "@/views/index-chart.vue";
export default {
  components: {
    indexChart,
  },
  data() {
    return {
      form: {
        name: "11111111111111111111111111",
        region: "",
        date1: "",
        date2: "",
        delivery: false,
        type: [],
        resource: "",
        desc: "",
      },
    };
  },
};

const chartData4 = {
  xAxis: {
    boundaryGap: false,
    axisLabel: {
      color: "rgba(255,255,255,0.8)",
    },
    splitLine: {
      show: true,
      lineStyle: {
        color: "rgba(255,255,255,0.15)",
        width: 1,
      },
    },
    axisLine: {
      show: false,
    },
    //坐标轴刻度
    axisTick: {
      show: false,
    },
    type: "category",
  },
  yAxis: {
    type: "category",
    axisLabel: {
      color: "rgba(255, 255, 255, 0.8)",
      // align: "center",
      show: false,
    },
    axisLine: {
      show: false,
    },
    splitLine: {
      show: false,
    },
    //坐标轴刻度
    axisTick: {
      show: false,
    },
  },
  legend: {
    itemHeight: 8,
    itemWidth: 11,
    left: "right",
    textStyle: {
      color: "#ffffff",
    },
    data: [
      {
        name: "径向精度",
        icon: "rect",
        itemStyle: {
          color: "#16CEB9",
        },
      },
      {
        name: "轴向精度",
        icon: "rect",
        itemStyle: {
          color: "#FEDB65",
        },
      },
    ],
  },
  grid: {
    containLabel: true,
    top: 30,
    right: 20,
    bottom: 10,
    left: 10,
  },
  series: [
    {
      name: "径向精度",
      type: "line",
      data: [3000, 3511, 287, 2461, 3416, 2416, 2558],
      smooth: true,
      symbol: "circle",
      symbolSize: 6,
      // label: {
      //   show: true,
      //   position: "top",
      //   color: "#ffffff",
      //   fontSize: 13,
      // },
      areaStyle: {
        color: {
          type: "linear",
          x: 0,
          y: 0,
          x2: 0,
          y2: 1,
          colorStops: [
            {
              offset: 0,
              color: "rgba(67, 234, 254, 0.5)", // 0% 处的颜色
            },
            {
              offset: 1,
              color: "rgba(67, 234, 254, 0)", // 0% 处的颜色
            },
          ],
          global: false, // 缺省为 false
        },
      },
      itemStyle: {
        color: "#020E28",
        borderColor: "#16CEB9",
        borderWidth: 2,
      },
      lineStyle: {
        color: "#16CEB9",
        width: 2,
        // shadowColor: "#7547FF",
        // shadowBlur: 10,
        // dashOffset: 10
      },
    },
    {
      type: "line",
      name: "轴向精度",
      symbol: "circle",
      symbolSize: 5,
      smooth: true,
      data: [1500, 2416, 2416, 1558, 3000, 3511, 1787],
      itemStyle: {
        color: "#020E28",
        borderColor: "#FEDB65",
        borderWidth: 2,
      },
      areaStyle: {
        color: {
          type: "linear",
          x: 0,
          y: 0,
          x2: 0,
          y2: 1,
          colorStops: [
            {
              offset: 0,
              color: "rgba(254, 219, 101, 0.5)", // 0% 处的颜色
            },
            {
              offset: 1,
              color: "rgba(254, 219, 101, 0)", // 0% 处的颜色
            },
          ],
          global: false, // 缺省为 false
        },
      },
      lineStyle: {
        width: 2,
        color: "#FEDB65",
      },
    },
  ],
};
const chartData3 = {
  xAxis: {
    type: "category",
    axisLabel: {
      color: "#ffffff",
      fontSize: 14,
    },
    splitLine: {
      show: false,
      lineStyle: {
        type: "dashed",
        color: "#979797",
      },
    },
    axisLine: {
      show: false,
    },
    axisTick: {
      show: false,
    },
  },
  yAxis: {
    type: "value",
    // name: "温度℃",
    // nameTextStyle: {
    //   color: "#ffffff",
    //   fontSize: 14,
    // },
    axisLabel: {
      color: "#ffffff",
      fontSize: 14,
    },
    splitLine: {
      lineStyle: {
        type: "dashed",
        color: "#979797",
        opacity: 0.7,
      },
    },
  },
  grid: {
    containLabel: true,
    top: 20,
    right: 0,
    bottom: 10,
    left: 0,
  },
  series: [
    {
      type: "line",
      data: [3000, 3511, 1787, 7461, 3416, 8416, 1558],
      symbol: "none",
      smooth: true,
      symbolSize: 6,
      label: {
        show: true,
        position: "top",
        color: "#ffffff",
        fontSize: 13,
      },
      itemStyle: {
        color: "#2AB8FF",
        borderColor: "#fff",
        borderWidth: 1,
      },
      lineStyle: {
        color: "#FEDB65",
        width: 3,
        shadowColor: "#7547FF",
        shadowBlur: 10,
        // dashOffset: 10
      },
    },
    {
      type: "line",
      data: [5000, 5000, 5000, 5000, 5000, 5000, 5000],
      symbol: "none",
      lineStyle: {
        color: "#2AB8FF",
        opacity: 0.7,
      },
    },
    {
      type: "line",
      symbol: "none",
      data: [7000, 7000, 7000, 7000, 7000, 7000, 7000],
      lineStyle: {
        color: new echarts.graphic.LinearGradient(1, 0, 0, 0, [
          {
            offset: 0,
            color: "#E0266E", // 0% 处的颜色
          },
          {
            offset: 1,
            color: "#FD9D70", // 100% 处的颜色
          },
        ]),
        opacity: 0.7,
      },
    },
  ],
};
const chartData2 = {
  xAxis: {
    // name: "转速*10/r.min",
    // nameTextStyle: {
    //   color: "rgba(255, 255, 255, 0.8)",
    //   nameLocation: "end",
    //   align: "left",
    // },
    boundaryGap: false,
    axisLabel: {
      color: "rgba(255,255,255,0.8)",
    },
    splitLine: {
      show: true,
      lineStyle: {
        color: "rgba(255,255,255,0.15)",
        width: 1,
      },
    },
    axisLine: {
      show: false,
    },
    //坐标轴刻度
    axisTick: {
      show: false,
    },
    type: "category",
  },
  yAxis: {
    type: "value",
    // nameLocation: "end",
    // name: "轴向刚度*10/Nm",
    // nameTextStyle: {
    //   color: "rgba(255, 255, 255, 0.8)",
    //   // align: "center",
    // },
    axisLabel: {
      color: "rgba(255, 255, 255, 0.8)",
      // align: "center",
      show: false,
    },
    axisLine: {
      show: false,
    },
    splitLine: {
      show: false,
    },
  },
  grid: {
    containLabel: true,
    top: 20,
    right: 10,
    bottom: 10,
    left: 20,
  },
  series: [
    {
      name: "径向精度",
      type: "line",
      data: [3000, 3511, 287, 2461, 3416, 2416, 2558],
      smooth: true,
      symbol: "circle",
      symbolSize: 6,
      // label: {
      //   show: true,
      //   position: "top",
      //   color: "#ffffff",
      //   fontSize: 13,
      // },
      areaStyle: {
        color: {
          type: "linear",
          x: 0,
          y: 0,
          x2: 0,
          y2: 1,
          colorStops: [
            {
              offset: 0,
              color: "rgba(67, 234, 254, 0.2)", // 0% 处的颜色
            },
            {
              offset: 1,
              color: "rgba(67, 234, 254, 0)", // 0% 处的颜色
            },
          ],
          global: false, // 缺省为 false
        },
      },
      itemStyle: {
        color: "#020E28",
        borderColor: "#16CEB9",
        borderWidth: 2,
      },
      lineStyle: {
        color: "#16CEB9",
        width: 2,
        // shadowColor: "#7547FF",
        // shadowBlur: 10,
        // dashOffset: 10
      },
    },
  ],
};
const chartData = {
  xAxis: {
    type: "category",
    axisLabel: {
      color: "#ffffff",
      fontSize: 14,
    },
    splitLine: {
      show: false,
    },
    axisLine: {
      show: false,
    },
    axisTick: {
      show: false,
    },
  },
  yAxis: {
    type: "value",
    name: "温度℃",
    nameTextStyle: {
      color: "#ffffff",
      fontSize: 14,
    },
    axisLabel: {
      color: "#ffffff",
      fontSize: 14,
    },
    axisTick: {
      show: true,
    },
    splitLine: {
      lineStyle: {
        type: "dashed",
        color: "#979797",
        opacity: 0.7,
      },
    },
  },
  grid: {
    containLabel: true,
    top: 40,
    right: 0,
    bottom: 10,
    left: 0,
  },
  series: [
    {
      type: "line",
      data: [10, 20, 15, 24, 35, 17, 26],
      symbol: "circle",
      smooth: true,
      symbolSize: 6,
      label: {
        show: true,
        position: "top",
        color: "#ffffff",
        fontSize: 13,
      },
      areaStyle: {
        color: {
          type: "linear",
          x: 0,
          y: 0,
          x2: 0,
          y2: 0.75,
          colorStops: [
            {
              offset: 0,
              color: "rgba(48, 190, 254, 0.3)", // 0% 处的颜色
            },
            {
              offset: 1,
              color: "rgba(48, 190, 254, 0)", // 0% 处的颜色
            },
          ],
          global: false, // 缺省为 false
        },
      },
      itemStyle: {
        color: "#2AB8FF",
        borderColor: "#fff",
        borderWidth: 1,
      },
      lineStyle: {
        color: "#2AB8FF",
        width: 2,
        shadowColor: "#2BE7DC",
        shadowBlur: 2,
        // dashOffset: 10
      },
    },
    {
      type: "line",
      data: [28, 28, 28, 28, 28, 28, 28],
      symbol: "none",
      lineStyle: {
        color: "#2CF4E5",
        opacity: 0.7,
      },
    },
    {
      type: "line",
      symbol: "none",
      data: [38, 38, 38, 38, 38, 38, 38],
      lineStyle: {
        color: new echarts.graphic.LinearGradient(1, 0, 0, 0, [
          {
            offset: 0,
            color: "#E0266E", // 0% 处的颜色
          },
          {
            offset: 1,
            color: "#FD9D70", // 100% 处的颜色
          },
        ]),
        opacity: 0.7,
      },
    },
  ],
};
</script>
<style lang="scss" scoped>
::v-deep {
  .el-form--inline .el-form-item {
    margin-right: 40px;
  }
  .form {
    .el-input .el-input__inner {
      background-image: url("../../../assets/images/offlineSimulation/form-item-bg.png");
      width: 152px;
      height: 34px;
    }
  }
}
.chart-container {
  display: grid;
  grid-template-columns: 478px 478px;
  grid-template-rows: 368px 368px;
  justify-content: space-between;
  grid-gap: 23px 0;
  .chart {
    padding: 20px 30px 0 20px;
    background: url("../../../assets/images/onlineDynamicSimulation/chart-bg.png");
  }
}
</style>

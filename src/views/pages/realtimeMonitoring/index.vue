<template>
  <div class="app-container">
    <el-card>
      <template #header>实时数据展示</template>
      <el-row :gutter="20">
        <el-col :span="8">
          <div ref="chart1" style="width: 100%; height: 300px"></div>
        </el-col>
        <el-col :span="8">
          <div ref="chart2" style="width: 100%; height: 300px"></div>
        </el-col>
        <el-col :span="8">
          <div ref="chart3" style="width: 100%; height: 300px"></div>
        </el-col>
      </el-row>
    </el-card>
    <el-card class="mt20">
      <template #header>处理后数据展示</template>
      <el-row :gutter="20">
        <el-col :span="8">
          <div ref="chart4" style="width: 100%; height: 300px"></div>
        </el-col>
        <el-col :span="8">
          <div ref="chart5" style="width: 100%; height: 300px"></div>
        </el-col>
        <el-col :span="8">
          <div ref="chart6" style="width: 100%; height: 300px"></div>
        </el-col>
      </el-row>
    </el-card>
  </div>
</template>

<script setup>
import * as echarts from "echarts";
import { onMounted, reactive } from "vue";
const { proxy } = getCurrentInstance();
// do not use same name with ref
const form = reactive({
  name: "",
  region: "",
  date1: "",
  date2: "",
  delivery: false,
  type: [],
  resource: "",
  desc: "",
});
const onSubmit = () => {
  console.log("submit!");
};

onMounted(() => {
  initChart();
});

const initChart = () => {
  const chart1 = echarts.init(proxy.$refs.chart1, "macarons");
  const chart2 = echarts.init(proxy.$refs.chart2, "macarons");
  const chart3 = echarts.init(proxy.$refs.chart3, "macarons");
  const chart4 = echarts.init(proxy.$refs.chart4, "macarons");
  const chart5 = echarts.init(proxy.$refs.chart5, "macarons");
  const chart6 = echarts.init(proxy.$refs.chart6, "macarons");
  const option = {
    title: {
      text: "Stacked Line",
      bottom: 0,
      x: "center",
    },
    xAxis: {
      type: "category",
      data: ["Mon", "Tue", "Wed", "Thu", "Fri", "Sat", "Sun"],
    },
    yAxis: {
      type: "value",
    },
    grid: {
      containLabel: true,
      top: 10,
      right: 10,
      bottom: 30,
      left: 10,
    },
    series: [
      {
        data: [150, 230, 224, 218, 135, 147, 260],
        type: "line",
        smooth: true,
      },
    ],
  };
  chart1.setOption(option);
  chart2.setOption(option);
  chart3.setOption(option);
  chart4.setOption(option);
  chart5.setOption(option);
  chart6.setOption(option);
  console.log(1);
};
</script>

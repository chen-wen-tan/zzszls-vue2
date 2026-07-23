<template>
  <div class="app-container white mt10" v-loading="loading">
    <div class="flex between mt15">
      <ul>
        <li class="block-item a">
          <div>
            <img
              src="../../../../assets/images/offlineSimulation/icon-1.png"
              alt=""
            />
            <span class="ml10 font-18">系数</span>
          </div>
          <el-form :model="form" class="mt20 form">
            <el-form-item label="轴承外圈热传导率" class="between">
              <div class="flex">
                <el-input class="input-diabled" value="60.5" disabled />
                <span class="ml10">W/(m·K)</span>
              </div>
            </el-form-item>
            <el-form-item label="空气的热传导率" class="between">
              <div class="flex">
                <el-input class="input-diabled" value="0.026" disabled />
                <span class="ml10">W/(m·K)</span>
              </div>
            </el-form-item>
            <el-form-item label="轴承外圈的线性热膨胀系数">
              <el-input class="input-diabled" value="11.7*1e-6" disabled />
            </el-form-item>
            <el-form-item label="轴承外圈与轴承座间的初始间隙">
              <div class="flex">
                <el-input class="input-diabled-2" value="10/1e6" disabled />
                <span class="ml10">m</span>
              </div>
            </el-form-item>
          </el-form>
        </li>
        <li class="block-item b mt20">
          <div class="flex-center-between">
            <div>
              <img
                src="../../../../assets/images/offlineSimulation/icon-3.png"
                alt=""
              />
              <span
                @click="chartChange(0)"
                :style="{ color: chartIndex == 0 ? '#fdba55' : '' }"
                class="pointer ml10"
                >传热系数随径向间隙变化</span
              >
              <el-divider direction="vertical"></el-divider>
              <span
                @click="chartChange(1)"
                :style="{ color: chartIndex == 1 ? '#fdba55' : '' }"
                class="pointer"
                >传热系数随温差变化</span
              >
            </div>
            <i
              class="el-icon-full-screen pointer"
              @click="handleFullScreen"
            ></i>
          </div>
          <index-chart
            ref="chart"
            :data="null"
            :width="437"
            :height="384"
            :icon="'offlineSimulation/icon-2.png'"
            :title="''"
          >
          </index-chart>
        </li>
      </ul>
      <ul>
        <li class="block-item c relative">
          <submitBtn @submit="submit" @reset="reset" />
          <div>
            <img
              src="../../../../assets/images/offlineSimulation/icon-3.png"
              alt=""
            />
            <span class="ml10">参数</span>
          </div>
          <el-form
            ref="formRef"
            :rules="rules"
            :model="form"
            label-width="129px"
            label-position="left"
            class="mt20 form"
          >
            <el-form-item label="轴承外圈外经B" prop="B">
              <el-input
                class="input"
                clearable
                placeholder="请输入轴承外圈外经B"
                v-model.trim="form.B"
              />
              <span class="ml10">米</span>
            </el-form-item>
            <el-form-item label="外圈厚度hring" prop="hring">
              <el-input
                class="input"
                clearable
                placeholder="请输入外圈厚度hring"
                v-model.trim="form.hring"
              />
              <span class="ml10">米</span>
            </el-form-item>
            <el-form-item label="座间厚度" prop="rhousing">
              <el-input
                class="input"
                clearable
                placeholder="请输入座间厚度"
                v-model.trim="form.rhousing"
              />
              <span class="ml10">米</span>
            </el-form-item>
            <el-form-item label="轴承宽度D" prop="D">
              <el-input
                class="input"
                clearable
                placeholder="请输入轴承宽度D"
                v-model.trim="form.D"
              />
              <span class="ml10">米</span>
            </el-form-item>
          </el-form>
        </li>
      </ul>
    </div>
  </div>
</template>
<style lang="scss" scoped>
::v-deep {
  label {
    font-weight: normal;
  }
  img {
    vertical-align: top;
  }
}

.input-diabled {
  background-image: url("../../../../assets/images/offlineSimulation/input-disabled-205-34.png");
  width: 205px;
  height: 34px;
  line-height: 34px;
}
.input-diabled-2 {
  background-image: url("../../../../assets/images/offlineSimulation/input-disabled-173-34.png");
  width: 173px;
  height: 34px;
  line-height: 34px;
}
.input {
  background-image: url("../../../../assets/images/offlineSimulation/input-266-34.png");
  background-size: cover;
  width: 266px;
  height: 34px;
  line-height: 34px;
}
.block-item {
  width: 478px;
  padding: 30px 20px 0 20px;
  &.a {
    background-image: url("../../../../assets/images/offlineSimulation/block-bg-478-328.png");
    height: 328px;
  }
  &.b {
    background-image: url("../../../../assets/images/offlineSimulation/block-bg-478-438.png");
    height: 438px;
  }
  &.c {
    background-image: url("../../../../assets/images/offlineSimulation/block-bg-478-328.png");
    height: 328px;
  }
}
</style>
<script>
import indexChart from "@/views/index-chart.vue";
import { bearing } from "@/api/maintain";
import submitBtn from "./submitBtn.vue";
import { EventBus } from "../../components/EventBus";
export default {
  components: {
    indexChart,
    submitBtn,
  },
  data() {
    return {
      form: {
        B: "0.025",
        hring: "0.00065",
        rhousing: "0.095",
        D: "0.052",
      },
      loading: false,
      rules: {
        B: [{ required: true, message: "轴承外圈外经B", trigger: "blur" }],
        hring: [{ required: true, message: "外圈厚度hring", trigger: "blur" }],
        rhousing: [{ required: true, message: "座间厚度", trigger: "blur" }],
        D: [{ required: true, message: "轴承宽度D", trigger: "blur" }],
      },
      chartIndex: 0,
      chartData: [],
    };
  },
  mounted() {
    this.submit();
  },
  methods: {
    handleFullScreen() {
      EventBus.$emit(
        "data-event",
        this.chartIndex == 0 ? "传热系数随径向间隙变化" : "传热系数随温差变化",
        "offlineSimulation/icon-3.png",
        this.chartData[this.chartIndex]
      );
    },
    reset() {
      this.resetForm("formRef");
      this.form = {
        B: "",
        hring: "",
        rhousing: "",
        D: "",
      };
    },
    chartChange(index) {
      this.chartIndex = index;
      this.setChart();
    },
    submit() {
      this.$refs.formRef.validate((valid) => {
        if (valid) {
          this.loading = true;

          bearing("4", this.form)
            .then((res) => {
              this.setChart(res.data);
            })
            .finally(() => {
              this.loading = false;
            });
        }
      });
    },
    setChart(data) {
      if (data) {
        const chartData1 = {
          xAxis: {
            data: data[0],
            name: "径向间隙/um",
            nameLocation: "center",
            nameTextStyle: {
              color: "rgba(255, 255, 255, 0.8)",
              align: "center",
              verticalAlign: "top",
            },
            nameGap: 25,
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
            nameLocation: "end",
            name: "传热系数/W/K",
            nameTextStyle: {
              color: "rgba(255, 255, 255, 0.8)",
              align: "left",
            },
            axisLabel: {
              color: "rgba(255, 255, 255, 0.8)",
            },
            axisLine: {
              show: false,
            },
            splitLine: {
              show: false,
            },
          },
          dataZoom: [
            {
              type: "slider",
              start: 0,
              end: 50,
              height: 20,
            },
          ],
          grid: {
            containLabel: true,
            top: 50,
            right: 40,
            bottom: 70,
            left: 0,
          },
          series: [
            {
              type: "line",
              name: "Fa=500N",
              symbol: "circle",
              symbolSize: 5,
              smooth: true,
              data: data[1],
              itemStyle: {
                color: "#FEDB65",
                borderColor: "#FEDB65",
                borderWidth: 2,
              },
              lineStyle: {
                width: 2,
                color: "#FEDB65",
              },
            },
          ],
        };
        const chartData2 = {
          xAxis: {
            data: data[2],
            name: "温差/K",
            nameLocation: "center",
            nameTextStyle: {
              color: "rgba(255, 255, 255, 0.8)",
              align: "center",
              verticalAlign: "top",
            },
            nameGap: 25,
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
            nameLocation: "end",
            name: "传热系数/W/K",
            nameTextStyle: {
              color: "rgba(255, 255, 255, 0.8)",
              align: "left",
            },
            axisLabel: {
              color: "rgba(255, 255, 255, 0.8)",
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
            top: 50,
            right: 40,
            bottom: 70,
            left: 0,
          },
          dataZoom: [
            {
              type: "slider",
              start: 0,
              end: 50,
              height: 20,
            },
          ],
          series: [
            {
              type: "line",
              name: "Fa=500N",
              symbol: "circle",
              symbolSize: 5,
              smooth: true,
              data: data[3],
              itemStyle: {
                color: "#2AB8FF",
                borderColor: "#2AB8FF",
                borderWidth: 2,
              },
              lineStyle: {
                width: 2,
                color: "#2AB8FF",
              },
            },
          ],
        };
        this.chartData = [chartData1, chartData2];
      }
      if (this.chartData.length) {
        this.$refs.chart.setChart(this.chartData[this.chartIndex]);
      }
    },
  },
};
</script>

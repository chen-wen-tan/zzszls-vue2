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
          <el-form
            :model="form"
            label-width="137px"
            label-position="left"
            class="mt20 form"
          >
            <el-form-item label="普朗多准数Pr">
              <el-input class="input-disabled" value="5.83" disabled />
            </el-form-item>
            <el-form-item label="流体的运动粘度v">
              <div class="flex">
                <el-input class="input-disabled" value="14.8*1e-6" disabled />
                <span class="ml10">m/s</span>
              </div>
            </el-form-item>
            <el-form-item label="热导率">
              <el-input class="input-disabled" value="0.025" disabled />
            </el-form-item>
          </el-form>
        </li>
        <li class="block-item b mt20">
          <index-chart
            ref="chart"
            :data="null"
            :width="437"
            :height="384"
            :icon="'offlineSimulation/icon-2.png'"
            :title="'电机与循环冷却液的对流换热系数'"
          >
          </index-chart>
        </li>
      </ul>
      <div class="block-item c relative">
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
          label-width="122px"
          label-position="left"
          class="mt20 form"
        >
          <el-form-item label="矩形槽宽hgap" prop="hgap">
            <el-input
              class="input"
              clearable
              placeholder="请输入矩形槽宽hgap"
              v-model="form.hgap"
            />
            <span class="ml10">米</span>
          </el-form-item>
          <el-form-item label="矩形槽长b" prop="b">
            <el-input
              class="input"
              clearable
              placeholder="请输入矩形槽长b"
              v-model="form.b"
            />
            <span class="ml10">米</span>
          </el-form-item>
        </el-form>
      </div>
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
.input-disabled {
  background-image: url("../../../../assets/images/offlineSimulation/input-disabled-212-34.png");
  width: 212px;
  height: 34px;
  line-height: 34px;
}
.input {
  background-image: url("../../../../assets/images/offlineSimulation/input-242-34.png");
  background-size: cover;
  width: 242px;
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
import submitBtn from "./submitBtn.vue";
import { motor212 } from "@/api/maintain";
export default {
  data() {
    return {
      loading: false,
      form: {
        hgap: "0.00425",
        b: "0.0125",
      },
      rules: {
        hgap: [
          { required: true, message: "请输入矩形槽宽hgap", trigger: "blur" },
        ],
        b: [{ required: true, message: "请输入矩形槽长b", trigger: "blur" }],
      },
    };
  },
  components: {
    indexChart,
    submitBtn,
  },
  methods: {
    reset() {
      this.resetForm("formRef");
      this.form = {
        hgap: "",
        b: "",
      };
    },
    submit() {
      this.$refs.formRef.validate((valid) => {
        if (valid) {
          this.loading = true;
          motor212(this.form)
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
      const chartData = {
        xAxis: {
          data: data[0],
          name: "水流率/m*3/s",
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
          name: "热传递系数/W/mK",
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
          right: 30,
          bottom: 30,
          left: 0,
        },
        series: [
          {
            name: "10000rpm",
            type: "line",
            data: data[1],
            smooth: true,
            symbol: "circle",
            symbolSize: 6,

            itemStyle: {
              color: "#2AB8FF",
              borderColor: "#2AB8FF",
              borderWidth: 2,
            },
            lineStyle: {
              color: "#2AB8FF",
              width: 2,
            },
          },
        ],
      };

      this.$refs.chart.setChart(chartData);
    },
  },
};
</script>

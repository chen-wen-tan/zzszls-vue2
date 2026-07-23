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
          <el-form label-width="207px" label-position="left" class="mt20">
            <el-form-item label="轴承内沟道曲率半径系数fi">
              <el-input class="input-disabled" value="0.523" disabled />
            </el-form-item>
            <el-form-item label="轴承外沟道曲率半径系数fo">
              <el-input class="input-disabled" value="0.523" disabled />
            </el-form-item>
            <el-form-item label="轴承结构相关系数z">
              <el-input class="input-disabled" value="0.001" disabled />
            </el-form-item>
            <el-form-item label="轴承结构相关系数y">
              <el-input class="input-disabled" value="0.33" disabled />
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
            :title="'轴承发热与转速预紧力变化关系'"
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
        <div class="scroll mt20">
          <el-form
            ref="formRef"
            :model="form"
            :rules="rules"
            label-width="200px"
            label-position="left"
          >
            <el-form-item prop="Dw" label="球的直径Dw">
              <el-input
                class="input"
                clearable
                v-model="form.Dw"
                placeholder="请输入球的直径Dw"
              />
              <span class="ml10">米</span>
            </el-form-item>
            <el-form-item prop="Dm" label="分布球的直径Dm">
              <el-input
                class="input"
                clearable
                v-model="form.Dm"
                placeholder="请输入分布球的直径Dm"
              />
              <span class="ml10">米</span>
            </el-form-item>
            <el-form-item prop="Z" label="球数Z">
              <el-input
                class="input"
                clearable
                v-model="form.Z"
                placeholder="请输入球数Z"
              />
            </el-form-item>
            <el-form-item prop="rho" label="球密度rho">
              <el-input
                class="input"
                clearable
                v-model="form.rho"
                placeholder="请输入球密度rho"
              />
              <span class="ml10">kg/m</span>
            </el-form-item>
            <el-form-item prop="rho1" label="球密度rho1">
              <el-input
                class="input"
                clearable
                v-model="form.rho1"
                placeholder="请输入球密度rho1"
              />
              <span class="ml10">kg/m</span>
            </el-form-item>
            <el-form-item prop="E1" label="内外圈弹性模量E1">
              <el-input
                class="input"
                clearable
                v-model="form.E1"
                placeholder="请输入内外圈弹性模量E1"
              />
              <span class="ml10">Pa</span>
            </el-form-item>
            <el-form-item prop="nu1" label="内外圈泊松比">
              <el-input
                class="input"
                clearable
                v-model="form.nu1"
                placeholder="请输入内外圈泊松比"
              />
            </el-form-item>
            <el-form-item prop="E2" label="滚珠弹性模具E2">
              <el-input
                class="input"
                clearable
                v-model="form.E2"
                placeholder="请输入滚珠弹性模具E2"
              />
              <span class="ml10">Pa</span>
            </el-form-item>
            <el-form-item prop="nu2" label="滚珠泊松比">
              <el-input
                class="input"
                clearable
                v-model="form.nu2"
                placeholder="请输入滚珠泊松比"
              />
            </el-form-item>
            <el-form-item prop="p" label="设置角接触球轴承的初始接触角p">
              <el-input
                class="input"
                clearable
                v-model="form.p"
                placeholder="请输入设置角接触球轴承的初始接触角p"
              />
              <span class="ml10">度</span>
            </el-form-item>
            <el-form-item prop="hf" label="预紧力数组hf">
              <el-input
                class="input"
                clearable
                v-model="form.hf"
                placeholder="数值用英文逗号分隔"
              />
              <span class="ml10">N</span>
            </el-form-item>
          </el-form>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import indexChart from "@/views/index-chart.vue";
import { bearing } from "@/api/maintain";
import submitBtn from "./submitBtn.vue";

export default {
  components: {
    indexChart,
    submitBtn,
  },
  data() {
    return {
      form: {
        Dw: "0.0222",
        Dm: "0.1253",
        Z: "16.0",
        rho: "3.2e3",
        rho1: "7.8e3",
        E1: "2.078e11",
        nu1: "0.3",
        E2: "3.14e11",
        nu2: "0.25",
        p: "15.0",
        hf: "100,300,500,700,900,1100,1300,1500",
      },
      loading: false,
      rules: {
        Dw: [{ required: true, message: "请输入球的直径Dw", trigger: "blur" }],
        Dm: [
          { required: true, message: "请输入分布球的直径Dm", trigger: "blur" },
        ],
        Z: [{ required: true, message: "请输入球数Z", trigger: "blur" }],
        rho: [{ required: true, message: "请输入球密度rho", trigger: "blur" }],
        rho1: [
          { required: true, message: "请输入球密度rho1", trigger: "blur" },
        ],
        E1: [
          {
            required: true,
            message: "请输入内外圈弹性模量E1",
            trigger: "blur",
          },
        ],
        nu1: [
          { required: true, message: "请输入内外圈泊松比", trigger: "blur" },
        ],
        E2: [
          { required: true, message: "请输入滚珠弹性模具E2", trigger: "blur" },
        ],
        nu2: [{ required: true, message: "请输入滚珠泊松比", trigger: "blur" }],
        p: [
          {
            required: true,
            message: "请输入设置角接触球轴承的初始接触角p",
            trigger: "blur",
          },
        ],
        hf: [
          {
            required: true,
            message: "请输入预紧力数组(数值用英文逗号分隔)",
            trigger: "blur",
          },
        ],
      },
    };
  },
  methods: {
    reset() {
      this.resetForm("formRef");
      this.form = {
        Dw: "",
        Dm: "",
        Z: "",
        rho: "",
        rho1: "",
        E1: "",
        nu1: "",
        E2: "",
        nu2: "",
        p: "",
        hf: "",
      };
    },
    submit() {
      this.$refs.formRef.validate((valid) => {
        if (valid) {
          this.loading = true;
          bearing("1", this.form)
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
      const hf = this.form.hf.split(",");
      const legendData = hf.map((item, index) => {
        return {
          name: `Fa=${hf[index]}N`,
          icon: "rect",
        };
      });
      const seriesData = data[1].map((item, index) => {
        return {
          name: `Fa=${hf[index]}N`,
          type: "line",
          data: data[1][index],
          smooth: true,
          symbol: "circle",
          symbolSize: 6,
          itemStyle: {
            borderWidth: 2,
          },
          lineStyle: {
            width: 2,
          },
        };
      });
      // return
      console.log(legendData);
      const chartData = {
        xAxis: {
          data: data[0],
          name: "转速/rpm",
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
          name: "轴承发热/W",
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
        legend: {
          itemHeight: 8,
          itemWidth: 11,
          top: 0,
          left: "right",
          textStyle: {
            color: "#ffffff",
          },
          type: "scroll",
          data: legendData,
          pageTextStyle: {
            color: "#ffffff",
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
          right: 20,
          bottom: 70,
          left: 10,
        },
        series: seriesData,
      };

      this.$refs.chart.setChart(chartData);
    },
  },
};
</script>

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
  background-image: url("../../../../assets/images/offlineSimulation/input-171-34.png");
  background-size: cover;
  width: 171px;
  height: 34px;
  line-height: 34px;
}
.block-item {
  width: 477px;
  padding: 30px 20px 0 20px;
  &.a {
    background-image: url("../../../../assets/images/offlineSimulation/block-bg-478-328.png");
    height: 328px;
  }
  &.b,
  &.c {
    background-image: url("../../../../assets/images/offlineSimulation/block-bg-478-438.png");
    height: 438px;
  }
  &.c {
    // background-image: url("../../../../assets/images/offlineSimulation/block-bg-478-786.png");
    // height: 786px;
    .scroll {
      height: 344px;
      overflow-y: scroll;
      padding-right: 10px;
    }
  }
}
</style>

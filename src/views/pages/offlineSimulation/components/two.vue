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
          <el-form label-width="130px" class="mt20">
            <el-form-item label="试验测得常数c0">
              <el-input class="input-disabled" value="9.7" disabled />
            </el-form-item>
            <el-form-item label="试验测得常数c1">
              <el-input class="input-disabled" value="5.33" disabled />
            </el-form-item>
            <el-form-item label="试验测得常数c2">
              <el-input class="input-disabled" value="0.8" disabled />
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
            :title="'轴承与空气热传递方式'"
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
          :model="form"
          :rules="rules"
          label-width="137px"
          label-position="left"
          class="mt20 form"
        >
          <el-form-item label="轴承外圈直径du" prop="du">
            <el-input
              class="input"
              type="number"
              clearable
              placeholder="请输入轴承外圈直径du"
              v-model="form.du"
            />
            <span class="ml10">米</span>
          </el-form-item>
          <el-form-item label="轴承内圈直径di" prop="di">
            <el-input
              class="input"
              type="number"
              clearable
              placeholder="请输入轴承内圈直径di"
              v-model="form.di"
            />
            <span class="ml10">米</span>
          </el-form-item>
          <el-form-item label="转速数组sp" prop="sp">
            <el-input
              class="input"
              clearable
              placeholder="请输入转速数组sp"
              v-model="form.sp"
            />
            <span class="ml10">rpm</span>
          </el-form-item>
        </el-form>
      </div>
    </div>
  </div>
</template>

<script>
import { bearing } from "@/api/maintain";
import indexChart from "@/views/index-chart.vue";
import submitBtn from "./submitBtn.vue";
export default {
  data() {
    return {
      loading: false,
      form: {
        du: "0.052",
        di: "0.025",
        sp: "10000,15000,20000",
      },
      rules: {
        du: [
          { required: true, message: "请输入轴承外圈直径du", trigger: "blur" },
        ],
        di: [
          { required: true, message: "请输入轴承内圈直径di", trigger: "blur" },
        ],
        sp: [
          {
            required: true,
            message: "请输入转速数组sp(数值用英文逗号分隔)",
            trigger: "blur",
          },
        ],
      },
    };
  },
  components: {
    indexChart,
    submitBtn,
  },
  methods: {
    handleFullscreen(element) {
      // 全屏前设置背景色
      element.style.background = "rgba(0,0,0,0.3)";
      if (element && element.requestFullscreen) {
        element.requestFullscreen().catch((err) => {
          console.error("Error attempting to enable full-screen mode:", err);
        });
      }
    },
    handleFullscreenExit() {
      if (document.exitFullscreen) {
        document.exitFullscreen();
      }
    },
    reset() {
      this.resetForm("formRef");
      this.form = {
        du: "",
        di: "",
        sp: "",
      };
    },
    submit() {
      this.$refs.formRef.validate((valid) => {
        if (valid) {
          this.loading = true;

          bearing("2", this.form)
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
      const sp = this.form.sp.split(",");
      const legendData = sp.map((item, index) => {
        return {
          name: `${sp[index]}rpm`,
          icon: "rect",
        };
      });
      const seriesData = data[1].map((item, index) => {
        return {
          name: `${sp[index]}rpm`,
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

      const chartData = {
        toolbox: {
          show: false,
          left:'center',
          feature: {
            dataZoom: {
              yAxisIndex: "none",
            },
            dataView: {
              readOnly: false,
            },
            magicType: {
              type: ["line", "bar"],
            },
            restore: {},
            saveAsImage: {},
              myFull: {
                show: true,
                title: "全屏",
                icon: "path://M432.45,595.444c0,2.177-4.661,6.82-11.305,6.82c-6.475,0-11.306-4.567-11.306-6.82s4.852-6.812,11.306-6.812C427.841,588.632,432.452,593.191,432.45,595.444L432.45,595.444z M421.155,589.876c-3.009,0-5.448,2.495-5.448,5.572s2.439,5.572,5.448,5.572c3.01,0,5.449-2.495,5.449-5.572C426.604,592.371,424.165,589.876,421.155,589.876L421.155,589.876z M421.146,591.891c-1.916,0-3.47,1.589-3.47,3.549c0,1.959,1.554,3.548,3.47,3.548s3.469-1.589,3.469-3.548C424.614,593.479,423.062,591.891,421.146,591.891L421.146,591.891zM421.146,591.891",
                onclick: () => {
                  const element = this.$refs.chart.$el;
                  this.handleFullscreen(element);
                  if (document.fullscreenElement) {
                    document.exitFullscreen().catch((error) => {
                      console.error("Failed to exit fullscreen:", error);
                    });
                  } else {
                    console.log("Document is not in fullscreen mode.");
                  }
                },
              },
          },
        },
        xAxis: {
          data: data[0],
          name: "空气流率/m/s",
          nameLocation: "center",
          nameTextStyle: {
            color: "rgba(255, 255, 255, 0.8)",
            align: "center",
            verticalAlign: "top",
          },
          nameGap: 25,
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
        legend: {
          // show: false,
          itemHeight: 8,
          itemWidth: 11,
          top: 0,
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
          top: 60,
          right: 20,
          bottom: 70,
          left: 0,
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
  background-image: url("../../../../assets/images/offlineSimulation/input-disabled-271-34.png");
  width: 271px;
  height: 34px;
  line-height: 34px;
}
.input {
  background-image: url("../../../../assets/images/offlineSimulation/input-257-34.png");
  width: 257px;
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

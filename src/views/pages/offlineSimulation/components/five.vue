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
            label-width="124px"
            label-position="left"
            class="mt20 form"
          >
            <el-form-item label="普朗多准数P">
              <el-input class="input-diabled" value="0.707" disabled />
            </el-form-item>
            <el-form-item label="流体的运动粘度">
              <el-input class="input-diabled" value="14.8*1e-6" disabled />
              <span class="ml10">m/s</span>
            </el-form-item>
            <el-form-item label="热导">
              <el-input class="input-diabled" value="0.025" disabled />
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
            :title="'定子与转子间对流换热系数'"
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
          label-width="168px"
          label-position="left"
          class="mt20 form"
        >
          <el-form-item label="定型尺寸hga" prop="hgap">
            <el-input
              class="input"
              clearable
              placeholder="请输入定型尺寸hga"
              v-model="form.hgap"
            />
            <span class="ml10">米</span>
          </el-form-item>
          <el-form-item label="轴承外圈直径dstator" prop="dstator">
            <el-input
              class="input"
              clearable
              placeholder="请输入轴承外圈直径dstator"
              v-model="form.dstator"
            />
            <span class="ml10">米</span>
          </el-form-item>
          <el-form-item label="轴承内圈直径droto" prop="drotor">
            <el-input
              class="input"
              clearable
              placeholder="请输入轴承内圈直径droto"
              v-model="form.drotor"
            />
            <span class="ml10">米</span>
          </el-form-item>
          <el-form-item prop="sp" label="转速数组rpm">
            <el-input
              class="input"
              clearable
              placeholder="数值用英文逗号分隔"
              v-model="form.sp"
            />
            <span class="ml10">rpm</span>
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
.input-diabled {
  background-image: url("../../../../assets/images/offlineSimulation/input-disabled-251-34.png");
  width: 251px;
  height: 34px;
  line-height: 34px;
}
.input {
  background-image: url("../../../../assets/images/offlineSimulation/input-222-34.png");
  background-size: cover;
  width: 222px;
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
<script>
import { motor5 } from "@/api/maintain";
import indexChart from "@/views/index-chart.vue";
import submitBtn from "./submitBtn.vue";
export default {
  data() {
    return {
      loading: false,
      form: {
        hgap: "0.0005",
        dstator: "0.027",
        drotor: "0.0245",
        sp: "10000,15000,20000",
      },
      rules: {
        hgap: [
          { required: true, message: "请输入定型尺寸hgap", trigger: "blur" },
        ],
        dstator: [
          {
            required: true,
            message: "请输入轴承外圈直径dstator",
            trigger: "blur",
          },
        ],
        drotor: [
          {
            required: true,
            message: "请输入轴承内圈直径drotor",
            trigger: "blur",
          },
        ],
        sp: [
          {
            required: true,
            message: "请输入转速数组(数值用英文逗号分隔)",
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
    reset() {
      this.resetForm("formRef");
      this.form = {
        hgap: "",
        dstator: "",
        drotor: "",
        sp: "",
      };
    },
    submit() {
      this.$refs.formRef.validate((valid) => {
        if (valid) {
          this.loading = true;
          motor5(this.form)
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
        xAxis: {
          data: data[0],
          name: "电机空气流率/m/s",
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
          name: "热传递系数/W/m² K",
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

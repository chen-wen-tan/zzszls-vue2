<template>
  <div class="app-container white">
    <div class="tab">
      <ul class="tab-1 flex text-center sy-bold font-18">
        <li
          :class="typeIndex == 0 ? 'active' : ''"
          @click="typeChange('btn_Rfz', 0)"
        >
          热仿真
        </li>
        <li
          :class="typeIndex == 1 ? 'active' : ''"
          @click="typeChange('btn_Dtfz', 1)"
          class="ml10"
        >
          动态仿真
        </li>
      </ul>
      <div v-if="typeIndex == 0" class="relative">
        <ul class="tab-2 flex mt10 sy-bold font-16">
          <li
            @click="tabChange(item, index)"
            class="pointer"
            :class="[tabIndex == index ? 'active' : '']"
            v-for="(item, index) in tabMenus"
            :key="index"
          >
            {{ item.title }}
          </li>
        </ul>
        <component :is="currentComponent" />
        <fullScreenChart />
      </div>
      <div v-else class="tab-3 white mt10">1</div>
    </div>
  </div>
</template>
<script>
import one from "./components/one.vue";
import two from "./components/two.vue";
import three from "./components/three.vue";
import four from "./components/four.vue";
import five from "./components/five.vue";
import six from "./components/six.vue";
import fullScreenChart from "../components/fullScreenChart.vue";
export default {
  components: {
    one,
    two,
    three,
    four,
    five,
    six,
    fullScreenChart,
  },
  data() {
    return {
      tabMenus: [
        {
          log: "btn_Zcfr",
          title: "轴承发热",
        },
        {
          log: "btn_Kqrcd",
          title: "空气热传导",
        },
        {
          log: "btn_Nwqrcd",
          title: "内外圈热传递",
        },
        {
          log: "btn_Zczjrcd",
          title: "轴承座间热传递",
        },
        {
          log: "btn_Qxdlhrzs",
          title: "气隙对流换热指数",
        },
        {
          log: "btn_Xhlqyjdlhrxh",
          title: "循环冷却夜间对流换热系数",
        },
      ],
      tabIndex: "0",
      typeIndex: 0,
      currentComponent: "one",
    };
  },
  methods: {
    typeChange(log, index) {
      console.log(log)
      this.typeIndex = index;
    },
    tabChange(item, index) {
      console.log(item.log);
      this.tabIndex = index;
      if (index == 0) {
        this.currentComponent = one;
      } else if (index == 1) {
        this.currentComponent = two;
      } else if (index == 2) {
        this.currentComponent = three;
      } else if (index == 3) {
        this.currentComponent = four;
      } else if (index == 4) {
        this.currentComponent = five;
      } else if (index == 5) {
        this.currentComponent = six;
      }
      // currentComponent.value = components[index];
    },
  },
};
</script>

<style lang="scss" scoped>
.tab {
  .tab-1 {
    height: 44px;
    padding-top: 6px;
    padding-left: 20px;
    line-height: 44px;
    background-image: url("../../../assets/images/offlineSimulation/tab-menu-bg.png");
    li {
      width: 109px;
      height: 32px;
      line-height: 32px;
      cursor: pointer;
      color: #a2a8b1;
      &:hover,
      &.active {
        color: #fdba55;
        background-image: url("../../../assets/images/offlineSimulation/tab-menu-item-bg.png");
      }
    }
  }
  .tab-2 {
    li {
      height: 23px;
      margin-right: 40px;
      padding-left: 10px;
      color: #a2a8b1;
      line-height: 1;
      &:hover,
      &.active {
        color: #fdba55;
        background: url("../../../assets/images/offlineSimulation/tab-item-2-bg.png")
          no-repeat;
      }
    }
    padding-left: 20px;
  }
}
.chart-container {
  display: grid;
  grid-template-columns: 858px 858px;
  grid-template-rows: 338px 338px;
  justify-content: space-between;
  grid-gap: 20px 0;
  .chart {
    padding: 30px 30px 0 20px;
    width: 858px;
    height: 338px;
    background: url("../../../assets/images/offlineSimulation/chart-bg.png");
  }
}
</style>

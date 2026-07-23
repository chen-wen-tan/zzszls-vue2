<template>
  <div class="app-container white relative">
    <div v-if="typeIndex == 0" class="relative tab">
      <ul class="flex sy-bold font-16">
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
    </div>
    <component :ref="currentComponent" :is="currentComponent" />
    <fullScreenChart />
  </div>
</template>

<script>
import one from "./components/one.vue";
import fullScreenChart from "../components/fullScreenChart.vue";
export default {
  components: {
    one,
    fullScreenChart,
  },
  data() {
    return {
      value: "",
      typeIndex: 0,
      currentComponent: "one",
      tabMenus: [
        {
          log: "btn_Zcfr",
          title: "手动调控",
        },
        {
          log: "btn_Kqrcd",
          title: "自动平衡",
        },
        {
          log: "btn_Kqrcd",
          title: "在线仿真",
        },
      ],
      tabIndex: "0",
    };
  },
  mounted() { 
  },
  methods: {
    tabChange(item, index) {
      console.log(item.log);
      this.tabIndex = index;
      this.$refs[this.currentComponent].setComponentVisible(index)
      // currentComponent.value = components[index];
    }, 
  },
};
</script>
<style lang="scss" scoped>
.tab {
  height: 44px;
  padding-top: 5px;
  line-height: 44px;
  background-image: url("../../../assets/images/offlineSimulation/tab-menu-bg.png");
  li {
    width: 123px;
    height: 34px;
    line-height: 34px;
    text-align: center;
    margin-right: 40px;
    padding-left: 10px;
    color: #a2a8b1;
    &:hover,
    &.active {
      color: #fdba55;
      background: url("../../../assets/images/virtualControl/tab-item-bg.png")
        no-repeat;
    }
  }
  padding-left: 20px;
}
// li {
//   width: 478px;
//   padding: 30px 30px 0 20px;
//   &:first-child {
//     height: 368px;
//     background: url("../../../assets/images/virtualControl/bg1.png");
//     background-size: cover;
//     .control {
//       margin-top: 25px;
//       margin-left: 47px;
//     }
//     .flex-center-between {
//       margin-top: 60px;
//     }
//   }
//   &:last-child {
//     height: 428px;
//     background: url("../../../assets/images/virtualControl/bg2.png");
//     .flex-center-between {
//       margin-top: 30px;
//     }
//   }
//   img {
//     vertical-align: top;
//   }
//   .input {
//     background: url("../../../assets/images/virtualControl/input.png");
//     background-size: cover;
//     width: 272px;
//     height: 34px;
//     line-height: 34px;
//   }
//   span.inline-block {
//     width: 154px;
//     height: 154px;
//     color: #9fbbcd;
//     line-height: 154px;
//     text-align: center;
//     background: url("../../../assets/images/virtualControl/start.png");
//     &.active {
//       color: #6ec5fc;
//     }
//   }
// }
</style>

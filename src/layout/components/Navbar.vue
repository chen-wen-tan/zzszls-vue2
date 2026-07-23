<template>
  <div class="navbar">
    <div style="opacity: 0;">
      <router-link to="/">
        <img
          style="margin: 0 auto"
          class="block"
          src="@/assets/images/navbar/logoTitle.png"
          alt=""
        />
      </router-link>
      <div class="time">{{ currentTime }}</div>
    </div>
    <el-row type="flex" justify="space-between" class="mt5 sy-bold">
      <div class="menu-left white">
        <ul>
          <li
            @click="toPage('/offlineSimulation', 'btn_Lxfz')"
            :class="setStyle('offlineSimulation')"
            class="menu-li menu-left-li"
          >
            离线仿真
          </li>
          <li
            @click="toPage('/onlineDynamicSimulation', 'btn_Zxdtfz')"
            :class="setStyle('onlineDynamicSimulation')"
            class="menu-li menu-left-li"
          >
            在线动态仿真
          </li>
          <li
            @click="toPage('/userManagement', 'btn_Rygl')"
            :class="setStyle('userManagement')"
            class="menu-li menu-left-li"
          >
            人员管理
          </li>
        </ul>
      </div>
      <div class="menu-right">
        <ul>
          <li
            v-if="$route.path.includes('abnormalFaultReport')"
            @click="toPage('/', 'btn_Fhzy')"
            :class="setStyle('abnormalFaultReport')"
            class="menu-li menu-right-li backhome"
          >
            返回主界面
          </li>
          <li @click="toPage('', 'btn_Gbmb')" class="menu-li menu-right-li">
            <a class="pointer">{{ hideMain ? "显示" : "关闭" }}面板</a>
          </li>
          <li
            @click="toPage('/maintenance', 'btn_Gzzd')"
            :class="setStyle('maintenance')"
            class="menu-li menu-right-li"
          >
            <router-link to="/maintenance">故障诊断</router-link>
          </li>
          <li
            @click="toPage('/virtualControl', 'btn_Zxdph')"
            :class="setStyle('virtualControl')"
            class="menu-li menu-right-li"
          >
            <router-link to="/virtualControl">在线动平衡</router-link>
          </li>
        </ul>
      </div>
    </el-row>
  </div>
</template>

<script>
import { mapGetters } from "vuex";
import Breadcrumb from "@/components/Breadcrumb";
import TopNav from "@/components/TopNav";
import Hamburger from "@/components/Hamburger";
import Screenfull from "@/components/Screenfull";
import SizeSelect from "@/components/SizeSelect";
import Search from "@/components/HeaderSearch";
import RuoYiGit from "@/components/RuoYi/Git";
import RuoYiDoc from "@/components/RuoYi/Doc";

export default {
  components: {
    Breadcrumb,
    TopNav,
    Hamburger,
    Screenfull,
    SizeSelect,
    Search,
    RuoYiGit,
    RuoYiDoc,
  },
  computed: {
    ...mapGetters(["sidebar", "avatar", "device"]),
    setting: {
      get() {
        return this.$store.state.settings.showSettings;
      },
      set(val) {
        this.$store.dispatch("settings/changeSetting", {
          key: "showSettings",
          value: val,
        });
      },
    },
    topNav: {
      get() {
        return this.$store.state.settings.topNav;
      },
    },
    userInfo: {
      get() {
        return this.$store.state.settings.topNav;
      },
    },
  },
  data() {
    return {
      currentTime: "",
      intervalId: "",
      backhomeVisible: false,
      hideMain: false,
    };
  },
  created() {
    this.currentTime = this.getCurrentTime();
    this.setCurrentTime();
  },
  beforeDestroy() {
    // 清除定时器，避免内存泄漏
    if (this.intervalId) {
      clearInterval(this.intervalId);
      this.intervalId = null; // 可选：将intervalId重置为null，表明定时器已被清除
    }
  },
  methods: {
    toPage(path, val) {
      if (path) {
        this.$router.push(path);
      } else {
        this.hideMain = !this.hideMain;
        this.$emit("hideMain", true);
      }
      console.log(val);
    },
    setStyle(path) {
      return this.$route.path.includes(path) ? "active" : "";
    },
    getCurrentTime() {
      const now = new Date();
      const year = now.getFullYear();
      const month = String(now.getMonth() + 1).padStart(2, "0");
      const day = String(now.getDate()).padStart(2, "0");
      const hour = String(now.getHours()).padStart(2, "0");
      const minute = String(now.getMinutes()).padStart(2, "0");
      const second = String(now.getSeconds()).padStart(2, "0");
      return `${year}-${month}-${day} ${hour}:${minute}:${second}`;
    },
    setCurrentTime() {
      this.intervalId = setInterval(() => {
        this.currentTime = this.getCurrentTime();
      }, 1000); // 1000毫秒 = 1秒
    },
    toggleSideBar() {
      this.$store.dispatch("app/toggleSideBar");
    },
    async logout() {
      this.$confirm("确定注销并退出系统吗？", "提示", {
        confirmButtonText: "确定",
        cancelButtonText: "取消",
        type: "warning",
      })
        .then(() => {
          this.$store.dispatch("LogOut").then(() => {
            location.href = "/index";
          });
        })
        .catch(() => {});
    },
  },
};
</script>

<style lang="scss" scoped>
.navbar {
  // height: 50px;
  overflow: hidden;
  text-align: center;
  position: relative;
  // padding-top: 66px;
  // background: #fff;
  box-shadow: 0 1px 4px rgba(0, 21, 41, 0.08);
  .time {
    color: #b3dde6;
    margin-bottom: -42px;
    margin-top: 22px;
  }
  ul {
    list-style: none;
    display: flex;
    grid-template-columns: 1fr 1fr;
    grid-gap: 0 28px;
    li.menu-li {
      float: left;
      width: 146px;
      height: 59px;
      line-height: 59px;
      text-align: center;
      // font-size: 20px;
      font-size: 20px;
      color: #ffffff;
      padding-top: 5px;
      cursor: pointer;
      &.active {
        color: #fdba55;
      }
      &.menu-left-li {
        background-image: url("../../assets/images/navbar/menu-1-bg.png");
        &:nth-of-type(2) {
          // width: 186px;
          // background-image: url("../../assets/images/navbar/menu-2-bg.png");
          background-image: url("../../assets/images/navbar/menu-1-bg.png");
        }
      }
      &.menu-right-li {
        background-image: url("../../assets/images/navbar/menu-3-bg.png");
      }
    }
  }

  .hamburger-container {
    line-height: 46px;
    height: 100%;
    float: left;
    cursor: pointer;
    transition: background 0.3s;
    -webkit-tap-highlight-color: transparent;

    &:hover {
      background: rgba(0, 0, 0, 0.025);
    }
  }

  .breadcrumb-container {
    float: left;
  }

  .topmenu-container {
    position: absolute;
    left: 50px;
  }

  .errLog-container {
    display: inline-block;
    vertical-align: top;
  }

  .right-menu {
    float: right;
    height: 100%;
    line-height: 50px;

    &:focus {
      outline: none;
    }

    .right-menu-item {
      display: inline-block;
      padding: 0 8px;
      height: 100%;
      font-size: 18px;
      color: #5a5e66;
      vertical-align: text-bottom;

      &.hover-effect {
        cursor: pointer;
        transition: background 0.3s;

        &:hover {
          background: rgba(0, 0, 0, 0.025);
        }
      }
    }

    .avatar-container {
      margin-right: 30px;

      .avatar-wrapper {
        margin-top: 5px;
        position: relative;

        .user-avatar {
          cursor: pointer;
          width: 40px;
          height: 40px;
          border-radius: 10px;
        }

        .el-icon-caret-bottom {
          cursor: pointer;
          position: absolute;
          right: -20px;
          top: 25px;
          font-size: 12px;
        }
      }
    }
  }
}
</style>

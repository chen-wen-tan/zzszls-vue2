<template>
  <el-table :data="tableData" height="300" :row-style="rowstyle">
    <el-table-column
      v-for="(item, index) in tableForm"
      :key="index"
      :prop="item.prop"
      :label="item.label"
      show-overflow-tooltip
    ></el-table-column>
  </el-table>
</template>
<script setup>
import { ref, onMounted, toRefs } from "vue";
// import { getHighwayTrafficApi } from '@/apis/predictTraffic'
const tableForm = [
  { prop: "a", label: "路名", width: 20 },
  { prop: "b", label: "趋势", width: 20 },
];
console.log(tableForm);
const tableData = [
  { a: 1, b: 2 },
  { a: 1, b: 2 },
  { a: 1, b: 2 },
  { a: 1, b: 2 },
  { a: 1, b: 2 },
  { a: 1, b: 2 },
  { a: 1, b: 2 },
  { a: 1, b: 2 },
  { a: 1, b: 2 },
];
const rowstyle = ({ row, rowIndex }) => {
  if (rowIndex % 2 === 0) {
    return {
      backgroundColor: "rgba(26,55,99,0.5)",
    };
  }
};
</script>
<style lang="scss" scoped>
.el-table {
  --el-table-border-color: transparent;
  --el-table-border: none;
  --el-table-text-color: #bdbdbe;
  --el-table-header-text-color: #bdbdbe;
  --el-table-row-hover-bg-color: transparent;
  --el-table-current-row-bg-color: transparent;
  --el-table-header-bg-color: transparent;
  --el-table-bg-color: transparent;
  --el-table-tr-bg-color: transparent;
  --el-table-expanded-cell-bg-color: transparent;
}
</style>

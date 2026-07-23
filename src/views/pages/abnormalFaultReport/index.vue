<template>
  <div class="app-container white">
    <el-form class="form" :model="form.value" :inline="true">
      <el-form-item label="异常状态：">
        <el-select
          :disabled="formDisabled"
          v-model="form.status"
          :placeholder="formDisabled ? '' : '请选择异常状态'"
        >
          <el-option value="1" label="1"></el-option>
        </el-select>
      </el-form-item>
      <el-form-item label="故障类型：">
        <el-select
          :disabled="formDisabled"
          v-model="form.type"
          :placeholder="formDisabled ? '' : '请选择故障类型'"
        >
          <el-option value="1" label="1"></el-option>
        </el-select>
      </el-form-item>
      <el-form-item label="发生位置：">
        <el-input
          :disabled="formDisabled"
          v-model="form.location"
          :placeholder="formDisabled ? '' : '请选择发生位置'"
        />
      </el-form-item>
      <el-form-item label="识别原因：">
        <el-select
          :disabled="formDisabled"
          v-model="form.reason"
          :placeholder="formDisabled ? '' : '请选择识别原因'"
        >
          <el-option value="1" label="1"></el-option>
        </el-select>
      </el-form-item>
      <el-form-item label="实际原因：">
        <el-input
          v-model="form.reason2"
          :disabled="formDisabled"
          :placeholder="formDisabled ? '' : '请输入实际原因'"
        />
      </el-form-item>
      <el-form-item label="建议措施：">
        <el-input
          v-model="form.measure"
          :disabled="formDisabled"
          :placeholder="formDisabled ? '' : '请输入建议措施'"
        />
      </el-form-item>
      <el-form-item label="实际措施：">
        <el-input
          v-model="form.measure2"
          :disabled="formDisabled"
          :placeholder="formDisabled ? '' : '请输入实际措施'"
        />
      </el-form-item>
      <el-form-item label="处理状态：">
        <el-input
          v-model="form.handleStatus"
          :disabled="formDisabled"
          :placeholder="formDisabled ? '' : '请输入处理状态'"
        />
      </el-form-item>
      <el-form-item label="">
        <el-button v-if="form.id" class="btn" :disabled="formDisabled"
          >保存</el-button
        >
      </el-form-item>
    </el-form>
    <div class="table">
      <div>
        <div class="flex">
          <img
            src="../../../assets/images/abnormalFaultReport/table-icon.png"
            alt=""
          />
          <span class="font-18 ml5">维护计划</span>
        </div>
        <el-table class="mt15" :data="tableData" :row-style="rowStyle">
          <el-table-column align="center" prop="status" label="异常状态" />
          <el-table-column align="center" prop="type" label="故障类型" />
          <el-table-column align="center" prop="location" label="发生位置" />
          <el-table-column align="center" prop="reason" label="识别原因" />
          <el-table-column align="center" prop="reason2" label="实际原因" />
          <el-table-column align="center" prop="measure" label="建议措施" />
          <el-table-column align="center" prop="measure2" label="实际措施" />
          <el-table-column
            align="center"
            prop="handleStatus"
            label="处理状态"
          />
          <el-table-column
            align="center"
            fixed="right"
            label="操作"
            min-width="120"
          >
            <template #default="scope">
              <el-button link type="primary" size="small"> 删除 </el-button>
              <el-button
                link
                type="primary"
                size="small"
                @click="handleClick(scope.row)"
                >编辑</el-button
              >
            </template>
          </el-table-column>
        </el-table>
      </div>
      <!-- <pagination
        v-show="total > 0"
        :total="total"
        :page="queryParams.pageNum"
        :limit="queryParams.pageSize"
        @pagination="getList"
      /> -->
      <pagination :total="250" :page="2" :pageSize="10"></pagination>
    </div>
  </div>
</template>

<script setup>
import * as echarts from "echarts";
import { onMounted, reactive } from "vue";
const { proxy } = getCurrentInstance();
const formDisabled = ref(true);
const data = reactive({
  form: {
    status: "",
    type: "",
    location: "",
    reason: "",
    reason2: "",
    measure: "",
    measure2: "",
    handleStatus: "",
    id: "",
  },
});
const { form } = toRefs(data);
console.log(form);

const rowStyle = ({ row, rowIndex }) => {
  if (rowIndex % 2 === 1) {
    return {
      backgroundColor: "rgba(26,55,99,0.5)",
    };
  }
};
const tableData = reactive([
  {
    status: 1,
    type: 3,
    location: "发动机运转3000转",
    reason: "进气系统故障",
    reason2: "ECU读取",
    measure: "更换进气口",
    measure2: "更换原装进气口",
    handleStatus: 2,
    id: 1,
  },
  {
    status: 1,
    type: 3,
    location: "发动机运转3000转",
    reason: "进气系统故障",
    reason2: "ECU读取",
    measure: "更换进气口",
    measure2: "更换原装进气口",
    handleStatus: 2,
    id: 2,
  },
]);

function handleClick(row) {
  formDisabled.value = false;
  form.value = { ...row }; 
}
</script>

<style lang="scss" scoped>
::v-deep {
  .form {
    .el-form-item__label {
      padding: 0;
    }
    .el-input__wrapper,
    .el-select__wrapper {
      background-image: url("../../../assets/images/offlineSimulation/form-item-bg.png");
      width: 152px;
      height: 34px;
    }
  }
}
.table {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 30px 30px 40px 20px;
  height: 778px;
  max-width: 1761px;
  background-size: cover;
  background: url("../../../assets/images/abnormalFaultReport/table-bg.png");
  p {
    width: 70px;
    height: 34px;
    line-height: 34px;
    background: conic-gradient(
      from 180deg at 100% 50%,
      #13ace8 0%,
      #0167e8 100%
    );
    border-radius: 2px;
  }
}

li {
  // float: left;
  display: flex;
  align-items: center;
  margin-bottom: 20px;
  margin-right: 30px;
  .inline-block {
    background: url("../../../assets/images/abnormalFaultReport/readonly.png");
    width: 152px;
    height: 34px;
    vertical-align: middle;
  }
}
// li+li{
//   margin-left: 12px;
// }
</style>

<template>
  <div class="app-container white" v-loading="data.loading">
    <div>
      <div class="flex between">
        <span class="flex">
          <img
            width="24"
            height="24"
            src="../../../assets/images/maintenance/maintenance-table-icon-2.png"
            alt=""
          />
          维护计划列表
        </span>
        <p class="btn" style="width: 70px">新增</p>
      </div>
      <el-table
        :data="tableData"
        style="margin-top: 16px"
        :row-style="rowStyle"
      >
        <el-table-column align="center" prop="Date" label="状态">
          <template #default="scope">
            <span :style="{ color: statusColor(scope.row.status) }">
              {{
                scope.row.status == 1
                  ? "完成"
                  : scope.row.status == 2
                  ? "等待"
                  : "预警中"
              }}
            </span>
          </template>
        </el-table-column>
        <el-table-column align="center" prop="Name" label="名称" />
        <el-table-column align="center" prop="Name" label="编号" />
        <el-table-column align="center" prop="Name" label="维护人" />
        <el-table-column align="center" prop="name" label="维护时间" />
        <el-table-column align="center" prop="Name" label="维护内容" />
        <el-table-column align="center" prop="Name" label="所需备件" />
        <el-table-column align="center" prop="Name" label="创建时间" />
        <el-table-column align="center" prop="Name" label="创建人" />
        <el-table-column align="center" label="操作" width="120">
          <template #default="scope">
            <el-button
              link
              type="primary"
              size="small"
              style="color: #fdba55"
              @click.prevent="deleteRow(scope.$index)"
            >
              删除
            </el-button>
            <el-button
              link
              style="color: #00b6ff"
              type="primary"
              size="small"
              @click.prevent="handleEdit(scope.$index)"
            >
              编辑
            </el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>
    <pagination
      :total="total"
      v-model:page="queryParams.pageNum"
      v-model:limit="queryParams.pageSize"
      @pagination="getList"
    />

    <el-dialog
      v-model="data.dialogVisible"
      center
      :show-close="false"
      :before-close="handleClose"
    >
      <template #header>
        <div class="dialog-header">维护计划</div>
      </template>
      <el-form class="form mt15" :model="data.form" label-width="80">
        <el-row :gutter="20">
          <el-col :span="8" :offset="0">
            <el-form-item label="名称：">
              <span>
                <el-input v-model="data.form.name" placeholder="请选择名称" />
              </span>
            </el-form-item>
          </el-col>
          <el-col :span="8" :offset="0">
            <el-form-item label="编号：">
              <span>
                <el-input v-model="data.form.name" placeholder="请选择编号" />
              </span>
            </el-form-item>
          </el-col>
          <el-col :span="8" :offset="0">
            <el-form-item label="状态：">
              <el-select v-model="data.form.value" placeholder="请选择状态">
                <el-option value="1" label="1"></el-option>
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="8" :offset="0">
            <el-form-item label="所需备件：">
              <el-select v-model="data.form.value" placeholder="请选择所需备件">
                <el-option value="1" label="1"></el-option>
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="8" :offset="0">
            <el-form-item label="维护人：">
              <el-select v-model="data.form.value" placeholder="请选择维护人">
                <el-option value="1" label="1"></el-option>
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="8" :offset="0">
            <el-form-item label="维护时间：">
              <el-date-picker
                v-model="data.form.date"
                type="datetime"
                clearable
                placeholder="请选择维护时间"
                format="YYYY/MM/DD HH:mm:ss"
              />
            </el-form-item>
          </el-col>
          <el-col :span="24" :offset="0">
            <el-form-item label="维护内容：">
              <el-input
                resize="none"
                type="textarea"
                v-model="data.form.value"
                placeholder="请输入维护内容"
              />
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button class="btn" @click="dialogVisible = false">
            确认
          </el-button>
          <el-button class="btn-2 ml30" color="transparent" @click="handleClose"
            >取消</el-button
          >
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import * as echarts from "echarts";
// import { computed, onMounted, reactive } from "vue";
const { proxy } = getCurrentInstance();
const data = reactive({
  loading: false,
  dialogVisible: false,
  form: {
    name: "11111111111111111111111111",
    region: "",
    date1: "",
    date2: "",
    delivery: false,
    type: [],
    resource: "",
    desc: "",
  },
});
const total = ref(50);
const pageNum = ref(1);
const pageSize = ref(10);
const queryParams = ref({
  pageNum: 1,
  pageSize: 10,
});
const statusColor = (status) => {
  return status == 1 ? "#16CEB9" : status == 2 ? "#FDBA55" : "#CE6961";
};
const rowStyle = ({ row, rowIndex }) => {
  if (rowIndex % 2 === 1) {
    return {
      backgroundColor: "rgba(26,55,99,0.5)",
    };
  }
};
// do not use same name with ref
const tableData = [
  {
    date: "2016-05-03",
    name: "Tom",
    address: "No. 189, Grove St, Los Angeles",
    status: 1,
  },
  {
    date: "2016-05-02",
    name: "Tom",
    address: "No. 189, Grove St, Los Angeles",
    status: 2,
  },
  {
    date: "2016-05-04",
    name: "Tom",
    address: "No. 189, Grove St, Los Angeles",
    status: 3,
  },
  {
    date: "2016-05-01",
    name: "Tom",
    address: "No. 189, Grove St, Los Angeles",
    status: 2,
  },
];

onMounted(() => {});

function getList() {}

function handleEdit(id) {
  data.dialogVisible = true;
  // data.loading = true;
  // editMaintenance(id).then((res) => {});
}

function handleClose() {
  data.dialogVisible = false;
}
</script>

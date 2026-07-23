<template>
  <div class="app-container white" v-loading="loading">
    <div>
      <div class="flex between">
        <span class="flex">
          <img
            width="24"
            height="24"
            src="../../../assets/images/maintenance/maintenance-table-icon-1.png"
            alt=""
          />
          阈值策略列表
        </span>
        <el-button class="btn" @click="handleAdd">新增</el-button>
      </div>
      <el-table
        :data="tableData"
        style="margin-top: 16px"
        :row-style="rowStyle"
      >
        <el-table-column show-overflow-tooltip align="center" prop="Date" label="状态">
          <template #default="scope">
            <span :style="{ color: statusColor(scope.row.status) }">
              {{
                scope.row.status == 1
                  ? "启用"
                  : scope.row.status == 2
                  ? "维护"
                  : "停用"
              }}
            </span>
          </template>
        </el-table-column>
        <el-table-column show-overflow-tooltip align="center" prop="name" label="名称" />
        <el-table-column show-overflow-tooltip align="center" prop="code" label="编号" />
        <el-table-column show-overflow-tooltip align="center" prop="userId" label="维护人" />
        <el-table-column show-overflow-tooltip align="center" label="策略">
          <template #default="scope">
            {{ getNodeLabel(scope.row.node) }}
            {{ getCompareLabel(scope.row.compare) }}
            {{ scope.row.value }}
          </template>
        </el-table-column>
        <el-table-column show-overflow-tooltip align="center" prop="noticeWay" label="通知方式" />
        <el-table-column show-overflow-tooltip align="center" prop="updateTime" label="更新时间" />
        <el-table-column show-overflow-tooltip align="center" prop="createUserId" label="创建人" />
        <el-table-column show-overflow-tooltip align="center" label="操作" width="120">
          <template #default="scope">
            <el-popconfirm
              title="确定删除吗？"
              @confirm="handleDelete(scope.row.id)"
            >
              <el-button
                style="color: #fdba55"
                type="text"
                size="mini"
                slot="reference"
                >删除</el-button
              >
            </el-popconfirm>
            <el-button
              type="text"
              size="mini"
              class="ml10"
              style="color: #00b6ff"
              @click.prevent="handleEdit(scope.row.id)"
            >
              编辑
            </el-button>
          </template>
        </el-table-column>
      </el-table>
    </div>
    <pagination
      :total="queryParams.total"
      :layout="'prev, pager, next'"
      :page="queryParams.current"
      :limit="queryParams.size"
      @pagination="getList"
    />

    <el-dialog
      center
      title="创建阈值策略"
      :visible.sync="dialogVisible"
      :show-close="false"
      :before-close="handleClose"
      :close-on-click-modal="false"
      :close-on-press-escape="false"
    >
      <el-form
        ref="formRef"
        class="form mt15"
        :rules="rules"
        :model="form"
        label-width="90px"
      >
        <el-row :gutter="0">
          <el-col :span="8">
            <el-form-item label="名称" prop="name">
              <span>
                <el-input v-model="form.name" placeholder="请选择名称" />
              </span>
            </el-form-item>
          </el-col>
          <el-col :span="8">
            <el-form-item label="编号" prop="code">
              <span>
                <el-input v-model="form.code" placeholder="请选择编号" />
              </span>
            </el-form-item>
          </el-col>
          <el-col :span="8">
            <el-form-item label="状态" prop="status">
              <el-select v-model="form.status" placeholder="请选择状态">
                <el-option value="1" label="启用"></el-option>
                <el-option value="2" label="维护"></el-option>
                <el-option value="3" label="停用"></el-option>
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="8">
            <el-form-item label="维护人" prop="userId">
              <el-select v-model="form.userId" placeholder="请选择维护人">
                <el-option value="1" label="1"></el-option>
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="16">
            <el-form-item label="策略" required>
              <el-row :gutter="20" type="flex">
                <el-col :span="8">
                  <el-form-item class="form-item-small" prop="node">
                    <el-select v-model="form.node" placeholder="请选择节点">
                      <el-option value="1" label="前轴承"></el-option>
                      <el-option value="2" label="后轴承"></el-option>
                      <el-option value="3" label="定子"></el-option>
                    </el-select>
                  </el-form-item>
                </el-col>
                <el-col :span="8">
                  <el-form-item class="form-item-small" prop="compare">
                    <el-select v-model="form.compare" placeholder="请选择结果">
                      <el-option value="1" label="大于"></el-option>
                      <el-option value="2" label="小于"></el-option>
                      <el-option value="3" label="不大于"></el-option>
                      <el-option value="4" label="不小于"></el-option>
                      <el-option value="5" label="区间"></el-option>
                    </el-select>
                  </el-form-item>
                </el-col>
                <el-col :span="8">
                  <el-form-item class="form-item-small" prop="value">
                    <el-input
                      type="number"
                      v-model="form.value"
                      placeholder="请输入数值"
                    />
                  </el-form-item>
                </el-col>
              </el-row>
            </el-form-item>
          </el-col>
          <el-col :span="8">
            <el-form-item label="通知方式" prop="noticeWay">
              <div>
                <el-select
                  v-model="form.noticeWay"
                  placeholder="请选择通知方式"
                >
                  <el-option value="1" label="1"></el-option>
                </el-select>
              </div>
            </el-form-item>
          </el-col>
          <el-col :span="16">
            <el-form-item label="处理方案" prop="treatment">
              <el-input
                resize="none"
                type="textarea"
                v-model="form.treatment"
                placeholder="请输入处理方案"
              />
            </el-form-item>
          </el-col>
        </el-row>
      </el-form>
      <div slot="footer">
        <el-button class="btn" @click="submit"> 确认 </el-button>
        <el-button class="btn-2 ml30" color="transparent" @click="handleClose"
          >取消</el-button
        >
      </div>
    </el-dialog>
  </div>
</template>

<script>
const getNodeLabel = (value) => {
  switch (value) {
    case 1:
      "前轴承";
    case 2:
      "后轴承";
    case 3:
      "定子";
  }
};
import {
  addThreshold,
  deleteThreshold,
  listThreshold,
  editThreshold,
} from "@/api/threshold";
export default {
  data() {
    return {
      loading: false,
      dialogVisible: false,
      form: {
        name: "",
        code: "",
        status: "",
        userId: "",
        node: "",
        compare: "",
        value: "",
        noticeWay: "",
        treatment: "",
      },
      queryParams: {
        current: 1,
        size: 10,
        total: 0,
      },
      rules: {
        name: [{ required: true, message: "请输入名称", trigger: "blur" }],
        code: [{ required: true, message: "请输入编号", trigger: "blur" }],
        status: [{ required: true, message: "请选择状态", trigger: "change" }],
        userId: [
          { required: true, message: "请选择维护人", trigger: "change" },
        ],
        node: [{ required: true, message: "请选择节点", trigger: "change" }],
        compare: [{ required: true, message: "请选择结果", trigger: "change" }],
        value: [{ required: true, message: "请输入数值", trigger: "blur" }],
        noticeWay: [
          { required: true, message: "请选择通知方式", trigger: "change" },
        ],
        treatment: [
          { required: true, message: "请输入处理方案", trigger: "blur" },
        ],
      },
      tableData: [],
    };
  },
  created() {
    this.getList();
  },
  methods: {
    getNodeLabel(value) {
      let t = "";
      switch (value) {
        case "1":
          t = "前轴承";
          break;
        case "2":
          t = "后轴承";
          break;
        case "3":
          t = "定子";
          break;
      }
      return t;
    },
    getCompareLabel(value) {
      let t = "";
      switch (value) {
        case "1":
          t = "大于";
          break;
        case "2":
          t = "小于";
          break;
        case "3":
          t = "不大于";
          break;
        case "4":
          t = "不小于";
          break;
        case "5":
          t = "区间";
          break;
      }
      return t;
    },
    submit() {
      this.$refs.formRef.validate((valid) => {
        if (valid) {
          const form = { ...this.form };
          const handleType = form.id ? editThreshold : addThreshold;
          this.loading = true;

          handleType(form)
            .then(() => {
              this.getList();
              this.handleClose();
              this.$message.success("操作成功");
            })
            .finally(() => {
              this.loading = false;
            });
        }
      });
    },
    handleAdd() {
      this.dialogVisible = true;
    },
    handleDelete(id) {
      this.loading = true;

      deleteThreshold(id)
        .then(() => {
          this.getList();
          this.$message.success("操作成功");
        })
        .finally(() => {
          this.loading = false;
        });
    },
    handleEdit(id) {
      this.loading = true;
      this.reset();

      listThreshold({
        size: -1,
        id,
      })
        .then((res) => {
          this.form = res.data;
          this.dialogVisible = true;
        })
        .finally(() => {
          this.loading = false;
        });
    },
    statusColor(status) {
      return status == 1 ? "#16CEB9" : status == 2 ? "#FDBA55" : "#CE6961";
    },
    rowStyle({ row, rowIndex }) {
      if (rowIndex % 2 === 1) {
        return {
          backgroundColor: "rgba(26,55,99,0.5)",
        };
      }
    },
    reset() {
      this.resetForm("form");
      this.form = {
        name: "",
        code: "",
        status: "",
        userId: "",
        node: "",
        compare: "",
        value: "",
        noticeWay: "",
        treatment: "",
      };
    },
    handleClose() {
      this.dialogVisible = false;
      this.reset();
    },
    getList() {
      this.loading = true;
      listThreshold(this.queryParams)
        .then((res) => {
          this.tableData = res.data.records;
          this.tableData.push(res.data.records[0]);
          this.tableData.push(res.data.records[0]);
          this.tableData.push(res.data.records[0]);
          this.tableData.push(res.data.records[0]);

          this.queryParams.current = res.data.current;
          this.queryParams.size = res.data.size;
          this.queryParams.total = res.data.total;
        })
        .finally(() => {
          this.loading = false;
        });
    },
  },
};
</script>
<style>
.el-dialog__header {
  padding-bottom: 5px;
}
.el-dialog__title {
  color: #fff;
}
</style>

<template>
  <div class="user-container">
    <el-row :gutter="10" type="flex" justify="space-between">
      <span>
        <el-button type="warning" plain @click="router.push('/')">
          返回主界面</el-button
        >
      </span>
      <span>
        <el-button type="primary" plain @click="handleAdd">新增</el-button>
      </span>
    </el-row>
    <el-card class="mt20" shadow="always" :body-style="{ padding: '0px' }">
      <el-table
        stripe
        v-loading="loading"
        :data="userList"
      >
        <el-table-column
          label="姓名"
          align="center"
          key="name"
          prop="name"
          :show-overflow-tooltip="true"
        />
        <el-table-column
          label="账号"
          align="center"
          key="username"
          prop="username"
          :show-overflow-tooltip="true"
        />
        <el-table-column label="状态" align="center" key="status">
          <template #default="scope"
            >{{ scope.row.status === 1 ? "启用" : "禁用" }}
          </template>
        </el-table-column>
        <el-table-column label="是否平台" align="center" key="isPlatform">
          <template #default="scope"
            >{{ scope.row.isPlatform === 1 ? "是" : "否" }}
          </template>
        </el-table-column>
        <el-table-column
          label="创建时间"
          align="center"
          prop="createTime"
          width="160"
        >
          <template #default="scope">
            <span>{{ parseTime(scope.row.createTime) }}</span>
          </template>
        </el-table-column>
        <el-table-column label="操作" align="center">
          <template #default="scope">
            <el-tooltip content="修改" placement="top">
              <el-button link type="primary" @click="handleUpdate(scope.row.id)"
                >编辑</el-button
              >
            </el-tooltip>
            <el-tooltip content="删除" placement="top">
              <el-button link type="primary" @click="handleDelete(scope.row.id)"
                >删除</el-button
              >
            </el-tooltip>
            <el-tooltip content="重置密码" placement="top">
              <el-button link type="primary" @click="handleResetPwd(scope.row)"
                >重置密码</el-button
              >
            </el-tooltip>
          </template>
        </el-table-column>
      </el-table>
      <pagination
        v-show="total > 0"
        :total="total"
        v-model:page="queryParams.current"
        v-model:limit="queryParams.size"
        @pagination="getList"
      />
    </el-card>

    <!-- 添加或修改用户配置对话框 -->
    <el-dialog
      center
      :title="title"
      v-model="open"
      width="500px"
      append-to-body
    >
      <el-form :model="form" :rules="rules" ref="userRef" label-width="80px">
        <el-form-item label="姓名" prop="name">
          <el-input
            v-model="form.name"
            placeholder="请输入姓名"
            maxlength="30"
          />
        </el-form-item>
        <el-form-item label="账号" prop="username">
          <el-input
            :disabled="form.id ? true : false"
            v-model="form.username"
            placeholder="请输入账号"
            clearable
          />
        </el-form-item>
        <el-form-item label="用户密码" prop="password">
          <el-input
            :disabled="form.id ? true : false"
            v-model="form.password"
            placeholder="请输入用户密码"
            type="password"
            show-password
            clearable
          />
        </el-form-item>
        <el-form-item label="状态">
          <el-radio-group v-model="form.status">
            <el-radio :value="1">启用</el-radio>
            <el-radio :value="2">禁用</el-radio>
          </el-radio-group>
        </el-form-item>
        <el-form-item label="平台用户">
          <el-radio-group v-model="form.isPlatform">
            <el-radio :value="1">是</el-radio>
            <el-radio :value="2">否</el-radio>
          </el-radio-group>
        </el-form-item>
        <el-form-item label="备注">
          <el-input
            v-model="form.remarks"
            type="textarea"
            placeholder="请输入内容"
          ></el-input>
        </el-form-item>
      </el-form>
      <template #footer>
        <div class="dialog-footer">
          <el-button type="primary" @click="submitForm">确 定</el-button>
          <el-button @click="cancel">取 消</el-button>
        </div>
      </template>
    </el-dialog>
  </div>
</template>

<script name="User">
import { getToken } from "@/utils/auth";
import {
  changeUserStatus,
  listUser,
  resetUserPwd,
  delUser,
  getUser,
  updateUser,
  addUser,
  deptTreeSelect,
} from "@/api/system/user";
export default {
  data() {
    return {
      userList: [],
      open: false,
      loading: false,
      title: "",
      form: {},
      queryParams: {
        current: 1,
        size: 10,
        username: undefined,
        phonenumber: undefined,
        status: undefined,
        deptId: undefined,
      },
      rules: {
        username: [
          { required: true, message: "账号不能为空", trigger: "blur" },
          // {
          //   min: 2,
          //   max: 20,
          //   message: "账号长度必须介于 2 和 20 之间",
          //   trigger: "blur",
          // },
        ],
        nickName: [
          { required: true, message: "用户昵称不能为空", trigger: "blur" },
        ],
        password: [
          { required: true, message: "用户密码不能为空", trigger: "blur" },
          {
            min: 5,
            max: 20,
            message: "用户密码长度必须介于 5 和 20 之间",
            trigger: "blur",
          },
          {
            pattern: /^[^<>"'|\\]+$/,
            message: "不能包含非法字符：< > \" ' \\\ |",
            trigger: "blur",
          },
        ],
        email: [
          {
            type: "email",
            message: "请输入正确的邮箱地址",
            trigger: ["blur", "change"],
          },
        ],
        phonenumber: [
          {
            pattern: /^1[3|4|5|6|7|8|9][0-9]\d{8}$/,
            message: "请输入正确的手机号码",
            trigger: "blur",
          },
        ],
      },
    };
  },
  methods: {
    getList() {
      this.loading = true;
      listUser(this.addDateRange(this.queryParams, this.dateRange)).then(
        (res) => {
          this.loading = false;
          this.userList = res.data.records;
          this.total = res.data.total;
        }
      );
    },
    handleDelete(id) {
      this.$modal
        .confirm("确认删除？")
        .then(function () {
          return delUser(id);
        })
        .then(() => {
          getList();
          this.$modal.msgSuccess("删除成功");
        })
        .catch(() => {});
    },
    handleResetPwd(row) {
      this
        .$prompt('请输入"' + row.username + '"的新密码', "提示", {
          confirmButtonText: "确定",
          cancelButtonText: "取消",
          closeOnClickModal: false,
          inputPattern: /^.{5,20}$/,
          inputErrorMessage: "用户密码长度必须介于 5 和 20 之间",
          inputValidator: (value) => {
            if (/<|>|"|'|\||\\/.test(value)) {
              return "不能包含非法字符：< > \" ' \\\ |";
            }
          },
        })
        .then(({ value }) => {
          resetUserPwd(row.userId, value).then((response) => {
            this.$modal.msgSuccess("修改成功，新密码是：" + value);
          });
        })
        .catch(() => {});
    },
    reset() {
      this.form = {
        userId: undefined,
        deptId: undefined,
        username: undefined,
        nickName: undefined,
        password: undefined,
        phonenumber: undefined,
        email: undefined,
        sex: undefined,
        status: "0",
        remarks: undefined,
        postIds: [],
        roleIds: [],
      };
      this.resetForm("userRef");
    },
    cancel() {
      this.open = false;
      reset();
    },
    handleAdd() {
      reset();
      //   getUser().then((response) => {
      //  this.postOptions = response.posts;
      //  this.roleOptions = response.roles;
      this.open = true;
      this.title = "添加用户";
      this.form.password = this.initPassword;
      //   });
    },
    handleUpdate(id) {
      reset();
      //   const userId = row.userId || this.ids;
      listUser({
        id,
        size: -1,
      }).then((response) => {
        this.form = response.data;
        //  this.postOptions = response.posts;
        //  this.roleOptions = response.roles;
        //  this.form.postIds = response.postIds;
        //  this.form.roleIds = response.roleIds;
        this.open = true;
        this.title = "修改用户";
        this.form.password = "123456";
      });
    },
    submitForm() {
      this.$refs["userRef"].validate((valid) => {
        if (valid) {
          console.log(form);
          // debugger;
          if (this.form.id != undefined) {
            updateUser(this.form).then((response) => {
              this.$modal.msgSuccess("修改成功");
              this.open = false;
              getList();
            });
          } else {
            addUser(this.form).then((response) => {
              this.$modal.msgSuccess("新增成功");
              this.open = false;
              getList();
            });
          }
        }
      });
    },
  },
};
</script>
<style lang="scss">
.user-container {
  padding: 20px;
  //   background-color: #ccc;
}
</style>

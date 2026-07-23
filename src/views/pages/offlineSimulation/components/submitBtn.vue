<template>
  <div style="position: absolute; top: 0; left: -130px">
    <el-button @click="$emit('submit')" class="btn submit-btn">
      开始分析
    </el-button>
    <br />
    <el-button @click="$emit('reset')" class="btn-2 submit-btn mt10">
      清空参数
    </el-button>
  </div>
</template>

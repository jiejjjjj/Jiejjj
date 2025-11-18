<template>
  <div class="login-page">
    <h2>用户登录</h2>
    <p>请输入用户名和密码（第一次登录即为注册）。</p>
    <form @submit.prevent="doLogin">
      <div class="field">
        <label>用户名</label>
        <input v-model="username" placeholder="用户名" />
      </div>
      <div class="field">
        <label>密码</label>
        <input v-model="password" type="password" placeholder="密码" />
      </div>
      <div style="margin-top:12px">
        <button class="btn" type="submit">用户登录</button>
      </div>
    </form>
  </div>
</template>

<script setup>
const emit = defineEmits(['login'])
import { ref } from 'vue'

const username = ref('')
const password = ref('')

const doLogin = () => {
  if (!username.value) {
    alert('请输入用户名')
    return
  }
  // 演示：将用户名和角色发送给父组件（role: 'user'）
  emit('login', { username: username.value, role: 'user' })
}
</script>

<style scoped>
.login-page{padding:20px;background:#fff;border-radius:8px;box-shadow:0 6px 12px rgba(0,0,0,0.04)}
.login-page h2{margin-bottom:8px}
.login-page p{color:#666;margin-bottom:12px}
.field{display:flex;flex-direction:column;gap:6px;margin-bottom:8px}
.field input{padding:8px;border:1px solid #eee;border-radius:6px}
.btn{background:#4CAF50;color:#fff;padding:8px 12px;border-radius:6px;border:none;cursor:pointer}
</style>

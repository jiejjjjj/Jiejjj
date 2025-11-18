<template>
  <div class="login-page">
    <h2>管理员登录</h2>
    <p>请输入管理员用户名和密码（第一次登录即为注册）。</p>
    <form @submit.prevent="doLogin">
      <div class="field">
        <label>用户名</label>
        <input v-model="username" placeholder="管理员用户名" />
      </div>
      <div class="field">
        <label>密码</label>
        <input v-model="password" type="password" placeholder="密码" />
      </div>
      <div style="margin-top:12px">
        <button class="btn" type="submit">管理员登录</button>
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
  emit('login', { username: username.value, role: 'admin' })
}
</script>

<style scoped>
.login-page{padding:20px;background:#fff;border-radius:8px;box-shadow:0 6px 12px rgba(0,0,0,0.04)}
.field{display:flex;flex-direction:column;gap:6px;margin-bottom:8px}
.field input{padding:8px;border:1px solid #eee;border-radius:6px}
.btn{background:#4CAF50;color:#fff;padding:8px 12px;border-radius:6px;border:none;cursor:pointer}
</style>
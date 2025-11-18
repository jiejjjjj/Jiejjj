<template>
  <div class="user-page">
    <h2>用户中心</h2>
    <p>欢迎，{{ username }}！这是用户界面。</p>
    <div class="user-info">
      <div class="avatar">{{ username ? username[0].toUpperCase() : 'U' }}</div>
      <div class="details">
        <div><strong>用户名：</strong>{{ username || '示例用户' }}</div>
        <div><strong>邮箱：</strong>{{ username ? username + '@example.com' : 'user@example.com' }}</div>
      </div>
    </div>
    <div style="margin-top:12px">
      <button class="btn secondary" @click="$emit('back')">返回</button>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  username: { type: String, default: '' }
})

const username = props.username
</script>

<style scoped>
.user-page{padding:20px;background:#fff;border-radius:8px;box-shadow:0 6px 12px rgba(0,0,0,0.04)}
.user-page h2{margin-bottom:8px}
.user-info{display:flex;gap:12px;align-items:center}
.avatar{width:72px;height:72px;border-radius:50%;background:#eee;display:flex;align-items:center;justify-content:center;color:#999;font-weight:700}
.details{color:#333}
.btn{background:var(--accent);color:#fff;padding:8px 12px;border-radius:6px;border:none;cursor:pointer}
.btn.secondary{background:var(--danger)}
</style>
<template>
  <div class="user-page">
    <h2>商户中心</h2>
    <p>欢迎，{{ username }}（商户）。</p>
    <div class="user-info">
      <div class="avatar">{{ username ? username[0].toUpperCase() : 'M' }}</div>
      <div class="details">
        <div><strong>用户名：</strong>{{ username || '商户' }}</div>
        <div><strong>角色：</strong>商户</div>
      </div>
    </div>

    <section class="merchant-form" style="margin-top:16px">
      <h3>添加售卖商品</h3>
      <div class="field"><label>商品名</label><input v-model="name" placeholder="例如：新鲜草莓" /></div>
      <div class="field"><label>单价（数字）</label><input v-model.number="price" type="number" step="0.01" placeholder="例如：35.9" /></div>
      <div class="field"><label>图片 URL</label><input v-model="image" placeholder="图片地址" /></div>
      <div style="margin-top:8px;display:flex;gap:8px">
        <button class="btn" @click="addProduct">添加商品</button>
        <button class="btn secondary" @click="$emit('back')">返回</button>
      </div>
      <p v-if="message" style="margin-top:8px;color:green">{{ message }}</p>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const props = defineProps({
  username: { type: String, default: '' }
})

const emit = defineEmits(['back', 'add-product'])

const username = props.username

const name = ref('')
const price = ref(null)
const image = ref('')
const message = ref('')

const addProduct = () => {
  if (!name.value) {
    alert('请输入商品名')
    return
  }
  // price 可以为空或数字，包装成字符串显示
  const priceStr = price.value ? `¥${Number(price.value).toFixed(2)}/斤` : ''
  const prod = {
    name: name.value,
    price: priceStr || '价格面议',
    image: image.value || '',
    origin: username || '未知',
  }
  emit('add-product', prod)
  message.value = `${name.value} 已添加到商品列表` 
  // 清空表单
  name.value = ''
  price.value = null
  image.value = ''
  setTimeout(() => (message.value = ''), 2500)
}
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
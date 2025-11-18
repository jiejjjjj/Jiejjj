<template>
  <div class="cart-page">
    <h2>购物车 ({{ cartItems.length }})</h2>
    <div v-if="cartItems.length === 0">购物车为空</div>
    <ul v-else class="cart-list">
      <li v-for="(item, idx) in cartItems" :key="item.id || idx" class="cart-item">
        <img class="cart-thumb" :src="item.image" :alt="item.name" />
        <div class="cart-meta">
          <div class="cart-title">{{ item.name }}</div>
          <div class="cart-price">{{ item.price }}</div>
          <div class="qty-controls">
            <button class="qty-btn" @click="$emit('change-quantity', idx, -1)">-</button>
            <span class="qty">{{ item.quantity }}</span>
            <button class="qty-btn" @click="$emit('change-quantity', idx, 1)">+</button>
          </div>
        </div>
        <div class="cart-actions">
          <button class="btn secondary" @click="$emit('remove', idx)">移除</button>
        </div>
      </li>
    </ul>

    <div class="cart-summary" v-if="cartItems.length > 0">
      <div class="total">总价: <strong>{{ formattedTotal }}</strong></div>
      <div style="margin-top:12px;display:flex;gap:8px;align-items:center">
        <button class="btn" @click="doCheckout">结算</button>
        <button class="btn" @click="$emit('back')">返回</button>
      </div>
    </div>
    <div v-else style="margin-top:12px">
      <button class="btn" @click="$emit('back')">返回</button>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  cartItems: { type: Array, default: () => [] }
})

const emit = defineEmits(['remove', 'change-quantity', 'checkout', 'back'])

const parsePrice = (priceStr) => {
  if (!priceStr) return 0
  const num = parseFloat(String(priceStr).replace(/[^\d.]/g, ''))
  return Number.isFinite(num) ? num : 0
}

const total = computed(() => {
  return props.cartItems.reduce((sum, it) => {
    const p = parsePrice(it.price)
    const q = it.quantity || 0
    return sum + p * q
  }, 0)
})

const formattedTotal = computed(() => {
  return `¥${total.value.toFixed(2)}`
})

const doCheckout = () => {
  // 示例逻辑：发出 checkout 事件，父组件可以决定清空购物车或其他操作
  emit('checkout', { total: total.value })
}
</script>

<style scoped>
.cart-page{padding:20px;background:#fff;border-radius:8px;box-shadow:0 6px 12px rgba(0,0,0,0.04)}
.cart-list{list-style:none;padding:0;margin:8px 0;display:flex;flex-direction:column;gap:10px}
.cart-item{display:flex;align-items:center;gap:12px;padding:8px;border:1px solid #f0f0f0;border-radius:8px}
.cart-thumb{width:100px;height:80px;object-fit:cover;border-radius:6px}
.cart-meta{flex:1}
.cart-title{font-weight:600}
.cart-price{color:var(--muted);margin-top:6px}
.qty-controls{display:flex;align-items:center;gap:8px;margin-top:8px}
.qty-btn{width:28px;height:28px;border-radius:4px;border:1px solid #eee;background:#fff;cursor:pointer}
.qty{min-width:28px;text-align:center}
.cart-actions{display:flex;gap:8px}
.cart-summary{display:flex;justify-content:space-between;align-items:center;margin-top:12px}
.total{font-size:16px}
.btn{background:var(--accent);color:#fff;padding:8px 12px;border-radius:6px;border:none;cursor:pointer}
.btn.secondary{background:var(--danger)}
</style>
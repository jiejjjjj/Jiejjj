<template>
  <div class="product-detail">
    <button class="back" @click="$emit('back')">← 返回</button>
    <div class="detail-card">
      <img class="detail-image" :src="product.image" :alt="product.name" />
      <div class="detail-body">
        <h2 class="name">{{ product.name }}</h2>
        <div class="origin">产地：{{ product.origin || '未知' }}</div>
        <div class="price">{{ product.price }}</div>
        <p class="desc" v-if="product.description">{{ product.description }}</p>
        <div class="actions">
          <button class="btn" @click="$emit('add-to-cart', product)">加入购物车</button>
          <button class="btn secondary" @click="$emit('back')">返回首页</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({ product: { type: Object, required: true } })
defineEmits(['add-to-cart', 'back'])
</script>

<style scoped>
.product-detail{padding:18px}
.back{background:none;border:none;color:var(--muted);cursor:pointer;margin-bottom:8px}
.detail-card{display:flex;gap:20px;background:#fff;padding:16px;border-radius:8px;box-shadow:0 6px 12px rgba(0,0,0,.04);align-items:flex-start}
.detail-image{width:360px;height:260px;object-fit:cover;border-radius:8px}
.detail-body{flex:1}
.name{font-size:22px;margin-bottom:6px}
.origin{color:#666;margin-bottom:6px}
.price{color:var(--danger);font-weight:700;margin-bottom:12px}
.desc{color:#444;margin-bottom:12px}
.actions{display:flex;gap:8px}
.btn{background:var(--accent);color:#fff;padding:8px 12px;border-radius:6px;border:none;cursor:pointer}
.btn.secondary{background:var(--danger)}
</style>

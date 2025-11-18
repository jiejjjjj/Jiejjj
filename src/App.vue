<template>
  <div id="app">
    <header class="header">
      <div class="container header-inner">
        <a class="logo">农鲜直供</a>
        <nav class="nav">
          <a class="nav-link" href="#" @click.prevent="view = 'home'">首页</a>
          <a class="nav-link" href="#">商品</a>
          <a class="nav-link" href="#" @click.prevent="view = 'cart'">购物车</a>
          <!-- 登录入口 -->
          <a class="nav-link" href="#" v-if="!currentUser.username" @click.prevent="view = 'login-user'">用户登录</a>
          <a class="nav-link" href="#" v-if="!currentUser.username" @click.prevent="view = 'login-admin'">管理员登录</a>
          <a class="nav-link" href="#" v-if="!currentUser.username" @click.prevent="view = 'login-merchant'">商户登录</a>
          <!-- 登录后显示角色专属操作 -->
          <a class="nav-link" href="#" v-if="currentUser.username && currentUser.role === 'user'" @click.prevent="view='user'">个人中心</a>
          <a class="nav-link" href="#" v-if="currentUser.username && currentUser.role === 'admin'" @click.prevent="view='admin'">管理员面板</a>
          <a class="nav-link" href="#" v-if="currentUser.username && currentUser.role === 'merchant'" @click.prevent="view='merchant'">商户中心</a>
          <a class="nav-link" href="#" v-if="currentUser.username" @click.prevent="logout">退出</a>
        </nav>
        <div class="actions">
          <input class="search" v-model="searchQuery" placeholder="搜索产品或产地" />
        </div>
      </div>
    </header>

    <main class="container">
    <Login v-if="view === 'login-user'" @login="doLogin" />
    <AdminLogin v-else-if="view === 'login-admin'" @login="doLogin" />
    <MerchantLogin v-else-if="view === 'login-merchant'" @login="doLogin" />
  <UserProfile v-else-if="view === 'user'" :username="currentUser.username" @back="view='home'" />
  <AdminProfile v-else-if="view === 'admin'" :username="currentUser.username" @back="view='home'" />
  <MerchantProfile v-else-if="view === 'merchant'" :username="currentUser.username" @back="view='home'" @add-product="handleAddProduct" />
  <Cart v-else-if="view === 'cart'" :cartItems="cartItems" @remove="removeFromCart" @change-quantity="changeQuantity" @checkout="handleCheckout" @back="view='home'" />
    <ProductDetail v-else-if="view === 'product-detail'" :product="selectedProduct" @add-to-cart="addToCart" @back="view='home'" />
    <template v-else>
      <!-- 两列布局：左侧主内容（products），右侧侧边栏（categories / cart） -->
      <div class="layout">
        <section class="left">
          <h2 class="section-title">热门推荐</h2>
          <div class="products">
            <article class="card" v-for="p in products" :key="p.id">
              <img :src="p.image" :alt="p.name" />
                          <div class="meta">
                            <div class="title">{{ p.name }}</div>
                            <div class="origin">产地：{{ p.origin }}</div>
                            <div class="price">{{ p.price }}</div>
                            <div class="desc" v-if="p.description">{{ p.description }}</div>
                          </div>
              <div class="card-actions">
                <button class="btn" @click="viewProductDetail(p.id)">详情</button>
                <button class="btn secondary" @click="addToCart(p)">加入</button>
              </div>
            </article>
          </div>
        </section>

        <aside class="right">
          <h3 class="section-title">分类 / 购物车</h3>
          <div class="sidebar-block">
            <strong>分类</strong>
            <ul class="simple-list">
              <li>
                <div>新鲜水果</div>
                <img class="cat-thumb" src="https://tse3-mm.cn.bing.net/th/id/OIP-C.L-Ll61QsJtOvdGtxeojbbQHaE7?w=273&h=182&c=7&r=0&o=7&pid=1.7&rm=3" alt="新鲜水果" />
              </li>
              <li>
                <div>有机蔬菜</div>
                <img class="cat-thumb" src="https://tse2-mm.cn.bing.net/th/id/OIP-C.vRWMjH_mFvIr8c7QTt9qDwHaE8?w=263&h=180&c=7&r=0&o=7&pid=1.7&rm=3" alt="有机蔬菜" />
              </li>
              <li>
                <div>农家肉类</div>
                <img class="cat-thumb" src="https://tse1-mm.cn.bing.net/th/id/OIP-C.BnzuyVNP5C21cXVNh3la8QHaE7?w=296&h=197&c=7&r=0&o=7&pid=1.7&rm=3" alt="农家肉类" />
              </li>
              <li>
                <div>特色干货</div>
                <img class="cat-thumb" src="https://tse3-mm.cn.bing.net/th/id/OIP-C.v5V574rXJWGiBX9UBf_nOwHaE7?w=261&h=180&c=7&r=0&o=7&pid=1.7&rm=3" alt="特色干货" />
              </li>
            </ul>
          </div>

          <div class="sidebar-block">
            <strong>购物车 ({{ cartItems.length }})</strong>
            <ul class="simple-list">
              <li v-for="(c, i) in cartItems" :key="i">
                <div>{{ c.name }} x {{ c.quantity }}</div>
                <img class="cat-thumb" :src="c.image" :alt="c.name" />
              </li>
              <li v-if="cartItems.length===0">购物车为空</li>
            </ul>
          </div>
        </aside>
      </div>
      </template>
    </main>

    <footer class="footer">
      <div class="container">© 2023 农鲜直供</div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Login from './components/Login.vue'
import UserProfile from './components/UserProfile.vue'
import AdminLogin from './components/AdminLogin.vue'
import MerchantLogin from './components/MerchantLogin.vue'
import AdminProfile from './components/AdminProfile.vue'
import MerchantProfile from './components/MerchantProfile.vue'
import Cart from './components/Cart.vue'
import ProductDetail from './components/ProductDetail.vue'

const view = ref('home')
const searchQuery = ref('')
const cartItems = ref([])
const currentUser = ref({ username: '', role: '' })
const selectedProduct = ref(null)

const doLogin = (payload) => {
  // 接收 username 和 role，根据 role 切换到不同界面
  const name = payload && payload.username ? payload.username : '示例用户'
  const role = payload && payload.role ? payload.role : 'user'
  currentUser.value = { username: name, role }
  if (role === 'admin') view.value = 'admin'
  else if (role === 'merchant') view.value = 'merchant'
  else view.value = 'user'
  // 持久化登录状态到 localStorage
  try {
    localStorage.setItem('vf_currentUser', JSON.stringify(currentUser.value))
  } catch (e) {
    console.warn('localStorage 保存失败', e)
  }
}

const removeFromCart = (index) => {
  if (index >= 0 && index < cartItems.value.length) {
    cartItems.value.splice(index, 1)
  }
}

const changeQuantity = (index, delta) => {
  const it = cartItems.value[index]
  if (!it) return
  const newQ = (it.quantity || 0) + delta
  if (newQ <= 0) {
    cartItems.value.splice(index, 1)
  } else {
    cartItems.value[index].quantity = newQ
  }
}

const handleCheckout = ({ total }) => {
  // 示例结算逻辑：提示并清空购物车
  alert(`结算总价：¥${Number(total).toFixed(2)}（示例逻辑）`)
  cartItems.value = []
}

const logout = () => {
  currentUser.value = { username: '', role: '' }
  view.value = 'home'
  try {
    localStorage.removeItem('vf_currentUser')
  } catch (e) {
    console.warn('localStorage 清除失败', e)
  }
}

onMounted(() => {
  // 启动时恢复登录状态
  try {
    const raw = localStorage.getItem('vf_currentUser')
    if (raw) {
      const parsed = JSON.parse(raw)
      if (parsed && parsed.username) {
        currentUser.value = parsed
        // 根据 role 恢复视图
        if (parsed.role === 'admin') view.value = 'admin'
        else if (parsed.role === 'merchant') view.value = 'merchant'
        else view.value = 'user'
      }
    }
  } catch (e) {
    console.warn('localStorage 读取失败', e)
  }
})

const products = ref([
  {
    id: 1,
    name: '新鲜草莓',
    origin: '山东烟台',
    price: '¥35.9/斤',
    description: '饱满多汁，口感酸甜，适合鲜食或制作果酱。',
    image:
      'https://tse1-mm.cn.bing.net/th/id/OIP-C.go8ge-SnMckuwRMGdkoHgAHaE7?w=286&h=191&c=7&r=0&o=7&pid=1.7&rm=3'
  },
  {
    id: 2,
    name: '有机生菜',
    origin: '河北张家口',
    price: '¥8.5/斤',
    description: '无农药残留，清脆嫩叶，适合沙拉和三明治。',
    image:
      'https://tse1-mm.cn.bing.net/th/id/OIP-C.cp9qRnWJC6RlyGNla0lLbwHaE7?w=264&h=180&c=7&r=0&o=7&pid=1.7&rm=3'
  },
  {
    id: 3,
    name: '农家土猪肉',
    origin: '四川成都',
    price: '¥42.0/斤',
    description: '传统农家散养，肉质紧实，风味醇厚，适合红烧与炖煮。',
    image:
      'https://images.unsplash.com/photo-1544025162-d76694265947?ixlib=rb-4.0.3&auto=format&fit=crop&w=500&q=80'
  },
  {
    id: 4,
    name: '干香菇',
    origin: '浙江丽水',
    price: '¥58.0/斤',
    description: '精选菌盖饱满，香气浓郁，适合煲汤和调味。',
    image:
      'https://tse1-mm.cn.bing.net/th/id/OIP-C.yPCrYVJvniWbGbM4PWJRmgHaE8?w=276&h=184&c=7&r=0&o=7&pid=1.7&rm=3'
  }
])

const viewProductDetail = (id) => {
  const prod = products.value.find((p) => p.id === id)
  if (prod) {
    selectedProduct.value = prod
    view.value = 'product-detail'
  } else {
    console.warn('未找到商品', id)
  }
}

const addToCart = (p) => {
  // 若已存在则增加数量，否则加入新项
  const idx = cartItems.value.findIndex((it) => it.id === p.id)
  if (idx !== -1) {
    cartItems.value[idx].quantity = (cartItems.value[idx].quantity || 0) + 1
    alert(`${p.name} 数量已增加，当前数量：${cartItems.value[idx].quantity}`)
  } else {
    cartItems.value.push({ ...p, quantity: 1 })
    alert(`${p.name} 已加入购物车`)
  }
}

const handleAddProduct = (prod) => {
  // 生成 id（当前最大 id + 1）
  const maxId = products.value.reduce((m, it) => (it.id && it.id > m ? it.id : m), 0)
  const newId = maxId + 1
  const newProd = {
    id: newId,
    name: prod.name,
    origin: prod.origin || '商户',
    price: prod.price || '价格面议',
    image: prod.image || ''
  }
  products.value.push(newProd)
  alert(`${newProd.name} 已添加到商品列表（ID: ${newId}）`)
  // 添加成功后回到首页以查看新商品
  view.value = 'home'
}
</script>

<style>
:root{--accent:#4CAF50;--danger:#f44336;--muted:#666}
*{box-sizing:border-box;margin:0;padding:0;font-family:Inter, Arial, sans-serif}
.container{max-width:100%;margin:0;padding:0 12px}
.layout{display:grid;grid-template-columns:1fr;gap:24px;align-items:start}
.left{width:100%}
.right{width:100%}
.header{background:transparent;box-shadow:none}
.header-inner{display:flex;align-items:center;justify-content:space-between;padding:12px 0}
.logo{font-weight:700;color:var(--accent)}
.nav{display:flex;gap:14px}
.nav-link{text-decoration:none;color:#333;font-weight:500}
.actions{min-width:180px}
.search{width:100%;padding:6px 10px;border:1px solid #eee;border-radius:6px}
.section-title{font-size:20px;color:#333;margin:18px 0}
.simple-list{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:16px;list-style:none;padding:0;margin:6px 0}
.simple-list li{margin:0;text-align:center}
.cat-thumb{width:100%;height:160px;object-fit:cover;border-radius:8px;margin-top:6px}
.products{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:24px}
.card{background:#fff;border-radius:8px;overflow:hidden;box-shadow:0 6px 12px rgba(0,0,0,.04);display:flex;flex-direction:column}
.card img{width:100%;height:160px;object-fit:cover}
.meta{padding:10px;flex:1}
.title{font-weight:600;color:#222}
.price{color:var(--danger);margin-top:6px}
.origin{color:#666;font-size:13px;margin-top:6px}
.desc{color:#444;font-size:13px;margin-top:8px;overflow:hidden;text-overflow:ellipsis;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical}
.card-actions{display:flex;gap:8px;padding:10px;border-top:1px solid #f5f5f5}
.btn{background:var(--accent);color:#fff;padding:8px 12px;border-radius:6px;border:none;cursor:pointer}
.btn.secondary{background:var(--danger)}
.footer{padding:20px 0;text-align:center;color:#888}
@media(max-width:600px){
  .nav{display:none}
  .actions{min-width:120px}
  /* 小屏时恢复单列布局 */
  .products{grid-template-columns:repeat(1,1fr)}
}
</style>
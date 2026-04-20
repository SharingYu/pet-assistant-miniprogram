<template>
  <div class="home-page">
    <!-- 宠物卡片轮播 -->
    <scroll-view class="pet-scroll" scroll-x="true">
      <div class="pet-card" 
           v-for="pet in pets" :key="pet.id" 
           @click="goPetDetail(pet.id)">
        <div class="pet-avatar">{{ pet.type === 'dog' ? '🐕' : pet.type === 'cat' ? '🐱' : '🐰' }}</div>
        <div class="pet-name">{{ pet.name }}</div>
        <div class="pet-breed">{{ pet.breed || '未知' }}</div>
      </div>
      <div class="pet-card add-card" @click="goAddPet">
        <div class="add-icon">+</div>
        <div class="add-text">添加宠物</div>
      </div>
    </scroll-view>

    <!-- 快捷入口 -->
    <div class="quick-actions">
      <div class="action-card" @click="switchTab('diagnosis')">
        <div class="action-icon">🔬</div>
        <div class="action-text">AI诊断</div>
      </div>
      <div class="action-card" @click="goRecord">
        <div class="action-icon">📋</div>
        <div class="action-text">健康记录</div>
      </div>
      <div class="action-card" @click="switchTab('community')">
        <div class="action-icon">🌟</div>
        <div class="action-text">宠友圈</div>
      </div>
      <div class="action-card" @click="switchTab('reminders')">
        <div class="action-icon">⏰</div>
        <div class="action-text">提醒</div>
      </div>
    </div>

    <!-- 近期提醒 -->
    <div class="section" v-if="upcomingReminders.length > 0">
      <div class="section-title">近期提醒</div>
      <div class="reminder-list">
        <div class="reminder-item" v-for="r in upcomingReminders" :key="r.id" @click="completeReminder(r)">
          <div class="reminder-icon">{{ getReminderIcon(r.type) }}</div>
          <div class="reminder-content">
            <div class="reminder-title">{{ r.title }}</div>
            <div class="reminder-meta">{{ r.petName }} · {{ formatDate(r.date) }}</div>
          </div>
          <div class="reminder-action" v-if="!r.done">✓</div>
        </div>
      </div>
    </div>

    <!-- 空状态 -->
    <div class="empty-state" v-if="pets.length === 0">
      <div class="empty-icon">🐾</div>
      <div class="empty-title">还没有宠物</div>
      <div class="empty-desc">点击上方添加按钮，添加您的毛孩子</div>
    </div>
  </div>
</template>

<script>
const STORAGE_KEYS = {
  PETS: 'pet_h5_pets',
  REMINDERS: 'pet_h5_reminders',
  TOKEN: 'pet_h5_token'
}

export default {
  data() {
    return {
      pets: [],
      reminders: []
    }
  },
  computed: {
    upcomingReminders() {
      const now = Date.now()
      return this.reminders
        .filter(r => !r.done && new Date(r.date).getTime() <= now + 7 * 24 * 60 * 60 * 1000)
        .slice(0, 5)
    }
  },
  onLoad() {
    this.loadData()
  },
  onShow() {
    this.loadData()
  },
  methods: {
    loadData() {
      try {
        const petsData = uni.getStorageSync(STORAGE_KEYS.PETS)
        this.pets = petsData ? JSON.parse(petsData) : []
        
        const remindData = uni.getStorageSync(STORAGE_KEYS.REMINDERS)
        this.reminders = remindData ? JSON.parse(remindData) : []
      } catch (e) {
        console.error('加载数据失败', e)
      }
    },
    switchTab(tab) {
      uni.switchTab({ url: '/pages/' + tab + '/index' })
    },
    goPetDetail(id) {
      uni.navigateTo({ url: '/pages/pet-detail/index?id=' + id })
    },
    goAddPet() {
      uni.navigateTo({ url: '/pages/add-pet/index' })
    },
    goRecord() {
      if (this.pets.length > 0) {
        this.goPetDetail(this.pets[0].id)
      } else {
        this.goAddPet()
      }
    },
    getReminderIcon(type) {
      const icons = { vaccine: '💉', deworm: '💊', checkup: '🏥', bath: '🛁', medicine: '💊', other: '📌' }
      return icons[type] || '📌'
    },
    formatDate(dateStr) {
      const d = new Date(dateStr)
      const now = new Date()
      const diff = d.getTime() - now.getTime()
      if (diff < 0) return '已过期'
      if (diff < 24 * 60 * 60 * 1000) return '今天'
      if (diff < 2 * 24 * 60 * 60 * 1000) return '明天'
      return d.toLocaleDateString('zh-CN', { month: 'short', day: 'numeric' })
    },
    completeReminder(r) {
      const idx = this.reminders.findIndex(x => x.id === r.id)
      if (idx !== -1) {
        this.reminders[idx].done = true
        uni.setStorageSync(STORAGE_KEYS.REMINDERS, JSON.stringify(this.reminders))
        uni.showToast({ title: '已完成', icon: 'success' })
      }
    }
  }
}
</script>

<style scoped>
.home-page { padding: 16px; }

.pet-scroll {
  display: flex;
  gap: 12px;
  overflow-x: auto;
  margin-bottom: 16px;
  padding-bottom: 8px;
}

.pet-card {
  flex-shrink: 0;
  width: 100px;
  background: #fff;
  border-radius: 16px;
  padding: 16px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}

.pet-card .pet-avatar { font-size: 40px; margin-bottom: 8px; }
.pet-card .pet-name { font-size: 14px; font-weight: 600; color: #333; margin-bottom: 4px; }
.pet-card .pet-breed { font-size: 12px; color: #999; }

.add-card { border: 2px dashed #ddd; background: #fafafa; }
.add-card .add-icon { font-size: 32px; color: #FF9500; margin-bottom: 4px; }
.add-card .add-text { font-size: 12px; color: #FF9500; }

.quick-actions {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
  margin-bottom: 20px;
}

.action-card {
  background: #fff;
  border-radius: 12px;
  padding: 16px 8px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}

.action-icon { font-size: 24px; margin-bottom: 6px; }
.action-text { font-size: 12px; color: #666; }

.section-title { font-size: 16px; font-weight: 600; color: #333; margin-bottom: 12px; }

.reminder-list { background: #fff; border-radius: 12px; overflow: hidden; }

.reminder-item {
  display: flex;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid #f0f0f0;
}

.reminder-item:last-child { border-bottom: none; }

.reminder-icon { font-size: 20px; margin-right: 12px; }

.reminder-content { flex: 1; }
.reminder-title { font-size: 14px; color: #333; }
.reminder-meta { font-size: 12px; color: #999; margin-top: 2px; }

.reminder-action { 
  width: 24px; height: 24px; 
  border: 2px solid #FF9500; 
  border-radius: 50%; 
  color: #FF9500; 
  font-size: 14px;
  display: flex; align-items: center; justify-content: center;
}

.empty-state { text-align: center; padding: 40px 20px; }
.empty-icon { font-size: 64px; margin-bottom: 16px; }
.empty-title { font-size: 18px; font-weight: 600; color: #333; margin-bottom: 8px; }
.empty-desc { font-size: 14px; color: #999; }
</style>

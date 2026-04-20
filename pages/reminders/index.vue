<template>
  <div class="reminders-page">
    <!-- 统计 -->
    <div class="stats">
      <div class="stat-item">
        <div class="stat-value">{{ pendingCount }}</div>
        <div class="stat-label">待处理</div>
      </div>
      <div class="stat-item">
        <div class="stat-value">{{ doneCount }}</div>
        <div class="stat-label">已完成</div>
      </div>
      <div class="stat-item">
        <div class="stat-value">{{ petsCount }}</div>
        <div class="stat-label">宠物数</div>
      </div>
    </div>

    <!-- 提醒列表 -->
    <div class="reminder-list">
      <div v-for="group in groupedReminders" :key="group.title" class="reminder-group">
        <div class="group-title">{{ group.title }}</div>
        <div class="reminder-items">
          <div class="reminder-item" v-for="r in group.items" :key="r.id" :class="{ done: r.done }">
            <div class="reminder-icon">{{ getIcon(r.type) }}</div>
            <div class="reminder-info">
              <div class="reminder-title">{{ r.title }}</div>
              <div class="reminder-meta">{{ r.petName }} · {{ formatDate(r.date) }}</div>
            </div>
            <div class="reminder-check" v-if="!r.done" @click="toggleDone(r)">✓</div>
            <div class="reminder-done-tag" v-else>已办</div>
          </div>
        </div>
      </div>
    </div>

    <!-- 空状态 -->
    <div class="empty-state" v-if="reminders.length === 0">
      <div class="empty-icon">⏰</div>
      <div class="empty-title">暂无提醒</div>
      <div class="empty-desc">添加提醒，不错过毛孩子的健康护理</div>
    </div>

    <!-- 添加按钮 -->
    <div class="fab" @click="showAddModal = true">+</div>
  </div>
</template>

<script>
const STORAGE_KEYS = { REMINDERS: 'pet_h5_reminders', PETS: 'pet_h5_pets' }

export default {
  data() { return { reminders: [], pets: [], showAddModal: false } },
  computed: {
    pendingCount() { return this.reminders.filter(r => !r.done).length },
    doneCount() { return this.reminders.filter(r => r.done).length },
    petsCount() { return this.pets.length },
    groupedReminders() {
      const groups = []
      const today = new Date(); today.setHours(0,0,0,0)
      const tomorrow = new Date(today); tomorrow.setDate(tomorrow.getDate() + 1)
      const week = new Date(today); week.setDate(week.getDate() + 7)
      
      const pending = this.reminders.filter(r => !r.done)
      const todayItems = pending.filter(r => { const d = new Date(r.date); d.setHours(0,0,0,0); return d.getTime() === today.getTime() })
      const tomorrowItems = pending.filter(r => { const d = new Date(r.date); d.setHours(0,0,0,0); return d.getTime() === tomorrow.getTime() })
      const weekItems = pending.filter(r => { const d = new Date(r.date); d.setHours(0,0,0,0); return d.getTime() > tomorrow.getTime() && d.getTime() <= week.getTime() })
      const laterItems = pending.filter(r => { const d = new Date(r.date); d.setHours(0,0,0,0); return d.getTime() > week.getTime() })
      
      if (todayItems.length) groups.push({ title: '今天', items: todayItems })
      if (tomorrowItems.length) groups.push({ title: '明天', items: tomorrowItems })
      if (weekItems.length) groups.push({ title: '本周', items: weekItems })
      if (laterItems.length) groups.push({ title: '更早', items: laterItems })
      
      return groups
    }
  },
  onLoad() { this.loadData() },
  onShow() { this.loadData() },
  methods: {
    loadData() {
      try {
        const r = uni.getStorageSync(STORAGE_KEYS.REMINDERS)
        this.reminders = r ? JSON.parse(r) : []
        const p = uni.getStorageSync(STORAGE_KEYS.PETS)
        this.pets = p ? JSON.parse(p) : []
      } catch (e) {}
    },
    getIcon(type) {
      const m = { vaccine: '💉', deworm: '💊', checkup: '🏥', bath: '🛁', medicine: '💊', other: '📌' }
      return m[type] || '📌'
    },
    formatDate(dateStr) {
      return new Date(dateStr).toLocaleDateString('zh-CN', { month: 'short', day: 'numeric' })
    },
    toggleDone(r) {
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
.reminders-page { padding: 16px; padding-bottom: 80px; }

.stats { display: flex; background: #fff; border-radius: 16px; padding: 16px; margin-bottom: 16px; gap: 20px; }
.stat-item { flex: 1; text-align: center; }
.stat-value { font-size: 24px; font-weight: 700; color: #FF9500; }
.stat-label { font-size: 12px; color: #999; margin-top: 4px; }

.reminder-group { margin-bottom: 20px; }
.group-title { font-size: 14px; color: #999; margin-bottom: 8px; padding-left: 4px; }

.reminder-items { background: #fff; border-radius: 12px; overflow: hidden; }
.reminder-item { display: flex; align-items: center; padding: 14px 16px; border-bottom: 1px solid #f5f5f5; }
.reminder-item:last-child { border-bottom: none; }
.reminder-item.done { opacity: 0.5; }

.reminder-icon { font-size: 24px; margin-right: 12px; }
.reminder-info { flex: 1; }
.reminder-title { font-size: 14px; color: #333; font-weight: 500; }
.reminder-meta { font-size: 12px; color: #999; margin-top: 2px; }

.reminder-check {
  width: 28px; height: 28px;
  border: 2px solid #FF9500;
  border-radius: 50%;
  color: #FF9500;
  font-size: 14px;
  display: flex; align-items: center; justify-content: center;
}
.reminder-done-tag { font-size: 12px; color: #52C41A; background: #E6F7E6; padding: 4px 10px; border-radius: 10px; }

.empty-state { text-align: center; padding: 60px 20px; }
.empty-icon { font-size: 64px; margin-bottom: 16px; }
.empty-title { font-size: 18px; font-weight: 600; color: #333; margin-bottom: 8px; }
.empty-desc { font-size: 14px; color: #999; }

.fab {
  position: fixed;
  right: 20px;
  bottom: 100px;
  width: 56px;
  height: 56px;
  background: #FF9500;
  border-radius: 50%;
  color: #fff;
  font-size: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 12px rgba(255, 149, 0, 0.4);
}
</style>

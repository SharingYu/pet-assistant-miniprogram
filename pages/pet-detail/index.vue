<template>
  <div class="pet-detail-page">
    <div class="pet-header">
      <div class="pet-avatar">{{ pet.type === 'dog' ? '🐕' : pet.type === 'cat' ? '🐱' : '🐰' }}</div>
      <div class="pet-info">
        <div class="pet-name">{{ pet.name }}</div>
        <div class="pet-meta">{{ pet.breed }} · {{ pet.gender === 'male' ? '♂ 公' : '♀ 母' }}</div>
      </div>
      <div class="edit-btn" @click="editPet">编辑</div>
    </div>

    <div class="info-card">
      <div class="info-row"><span class="label">体重</span><span class="value">{{ pet.weight || '-' }} kg</span></div>
      <div class="info-row"><span class="label">生日</span><span class="value">{{ pet.birthday || '-' }}</span></div>
      <div class="info-row"><span class="label">绝育</span><span class="value">{{ pet.neutered ? '是' : '否' }}</span></div>
    </div>

    <div class="section">
      <div class="section-title">健康记录</div>
      <div class="health-records">
        <div class="record-item" v-for="r in healthRecords" :key="r.id">
          <div class="record-icon">{{ r.icon }}</div>
          <div class="record-content">
            <div class="record-title">{{ r.title }}</div>
            <div class="record-date">{{ r.date }}</div>
          </div>
        </div>
        <div class="empty-hint" v-if="healthRecords.length === 0">暂无健康记录</div>
      </div>
    </div>
  </div>
</template>

<script>
const STORAGE_KEY = 'pet_h5_pets'

export default {
  data() { return { pet: {}, healthRecords: [] } },
  onLoad(options) {
    const pets = JSON.parse(uni.getStorageSync(STORAGE_KEY) || '[]')
    this.pet = pets.find(p => p.id === options.id) || {}
    // TODO: 加载健康记录
  },
  methods: {
    editPet() { uni.navigateTo({ url: '/pages/add-pet/index?id=' + this.pet.id }) }
  }
}
</script>

<style scoped>
.pet-detail-page { padding: 16px; }

.pet-header { background: #fff; border-radius: 16px; padding: 20px; display: flex; align-items: center; margin-bottom: 16px; }
.pet-avatar { font-size: 56px; margin-right: 16px; }
.pet-info { flex: 1; }
.pet-name { font-size: 20px; font-weight: 700; color: #333; }
.pet-meta { font-size: 14px; color: #999; margin-top: 4px; }
.edit-btn { color: #FF9500; font-size: 14px; }

.info-card { background: #fff; border-radius: 16px; padding: 16px; margin-bottom: 16px; }
.info-row { display: flex; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid #f5f5f5; }
.info-row:last-child { border-bottom: none; }
.info-row .label { color: #999; font-size: 14px; }
.info-row .value { color: #333; font-size: 14px; }

.section-title { font-size: 16px; font-weight: 600; color: #333; margin-bottom: 12px; }
.health-records { background: #fff; border-radius: 12px; overflow: hidden; }
.record-item { display: flex; align-items: center; padding: 14px 16px; border-bottom: 1px solid #f5f5f5; }
.record-item:last-child { border-bottom: none; }
.record-icon { font-size: 24px; margin-right: 12px; }
.record-title { font-size: 14px; color: #333; }
.record-date { font-size: 12px; color: #999; margin-top: 2px; }
.empty-hint { padding: 30px; text-align: center; color: #999; font-size: 14px; }
</style>

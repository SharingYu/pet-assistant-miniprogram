<template>
  <div class="add-pet-page">
    <div class="form-card">
      <div class="form-item">
        <label>宠物名称</label>
        <input v-model="form.name" placeholder="请输入宠物名称" />
      </div>
      <div class="form-item">
        <label>宠物类型</label>
        <div class="type-selector">
          <div class="type-btn" :class="{ active: form.type === 'dog' }" @click="form.type = 'dog'">🐕 狗</div>
          <div class="type-btn" :class="{ active: form.type === 'cat' }" @click="form.type = 'cat'">🐱 猫</div>
          <div class="type-btn" :class="{ active: form.type === 'other' }" @click="form.type = 'other'">🐰 其他</div>
        </div>
      </div>
      <div class="form-item">
        <label>品种</label>
        <input v-model="form.breed" placeholder="如：金毛、英短等" />
      </div>
      <div class="form-item">
        <label>生日</label>
        <picker mode="date" :value="form.birthday" @change="onBirthdayChange">
          <div class="picker-value">{{ form.birthday || '请选择' }}</div>
        </picker>
      </div>
      <div class="form-item">
        <label>体重 (kg)</label>
        <input v-model="form.weight" type="digit" placeholder="如：10.5" />
      </div>
      <div class="form-item">
        <label>性别</label>
        <div class="type-selector">
          <div class="type-btn" :class="{ active: form.gender === 'male' }" @click="form.gender = 'male'">♂ 公</div>
          <div class="type-btn" :class="{ active: form.gender === 'female' }" @click="form.gender = 'female'">♀ 母</div>
        </div>
      </div>
      <div class="form-item">
        <label>是否已绝育</label>
        <switch :checked="form.neutered" @change="form.neutered = $event.detail.value" color="#FF9500" />
      </div>
      <button class="btn-submit" @click="savePet">保存</button>
    </div>
  </div>
</template>

<script>
const STORAGE_KEY = 'pet_h5_pets'

export default {
  data() {
    return {
      form: { name: '', type: 'dog', breed: '', birthday: '', weight: '', gender: 'male', neutered: false }
    }
  },
  onLoad(options) {
    if (options.id) {
      const pets = JSON.parse(uni.getStorageSync(STORAGE_KEY) || '[]')
      const pet = pets.find(p => p.id === options.id)
      if (pet) this.form = { ...pet }
    }
  },
  methods: {
    onBirthdayChange(e) { this.form.birthday = e.detail.value },
    savePet() {
      if (!this.form.name) {
        uni.showToast({ title: '请输入宠物名称', icon: 'none' })
        return
      }
      const pets = JSON.parse(uni.getStorageSync(STORAGE_KEY) || '[]')
      const id = this.form.id || Date.now().toString()
      const pet = { ...this.form, id }
      
      const idx = pets.findIndex(p => p.id === id)
      if (idx !== -1) pets[idx] = pet
      else pets.push(pet)
      
      uni.setStorageSync(STORAGE_KEY, JSON.stringify(pets))
      uni.showToast({ title: '保存成功', icon: 'success' })
      setTimeout(() => uni.navigateBack(), 1000)
    }
  }
}
</script>

<style scoped>
.add-pet-page { padding: 16px; }

.form-card { background: #fff; border-radius: 16px; padding: 20px; }

.form-item { margin-bottom: 20px; }
.form-item label { display: block; font-size: 14px; color: #333; font-weight: 500; margin-bottom: 8px; }
.form-item input {
  width: 100%;
  padding: 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
  box-sizing: border-box;
}

.type-selector { display: flex; gap: 12px; }
.type-btn {
  flex: 1;
  padding: 12px;
  text-align: center;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
}
.type-btn.active { border-color: #FF9500; background: #FFF3E0; color: #FF9500; }

.picker-value { padding: 12px; border: 1px solid #ddd; border-radius: 8px; color: #999; }

.btn-submit {
  width: 100%;
  background: #FF9500;
  color: #fff;
  border: none;
  border-radius: 24px;
  padding: 14px;
  font-size: 16px;
  margin-top: 10px;
}
</style>

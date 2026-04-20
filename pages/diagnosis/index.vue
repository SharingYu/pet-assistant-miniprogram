<template>
  <div class="diagnosis-page">
    <!-- Step 1: 选择宠物 -->
    <div class="step-section" v-if="step === 1">
      <div class="step-title">选择宠物</div>
      <div class="pet-select-grid">
        <div class="pet-select-card" 
             v-for="pet in pets" :key="pet.id"
             @click="selectPet(pet)">
          <div class="pet-avatar">{{ pet.type === 'dog' ? '🐕' : pet.type === 'cat' ? '🐱' : '🐰' }}</div>
          <div class="pet-name">{{ pet.name }}</div>
        </div>
        <div class="pet-select-card empty" @click="goAddPet">
          <div class="add-icon">+</div>
          <div class="add-text">添加宠物</div>
        </div>
      </div>
    </div>

    <!-- Step 2: 选择诊断类型 -->
    <div class="step-section" v-if="step === 2">
      <div class="step-title">选择诊断类型</div>
      <div class="type-grid">
        <div class="type-card" v-for="t in types" :key="t.id" @click="selectType(t)">
          <div class="type-icon">{{ t.icon }}</div>
          <div class="type-name">{{ t.name }}</div>
          <div class="type-desc">{{ t.desc }}</div>
        </div>
      </div>
      <button class="btn-back" @click="step = 1">返回</button>
    </div>

    <!-- Step 3: 上传图片 -->
    <div class="step-section" v-if="step === 3">
      <div class="step-title">上传图片</div>
      <div class="upload-zone" @click="chooseImage">
        <div v-if="!imageSrc" class="upload-hint">
          <div class="upload-icon">📷</div>
          <div class="upload-text">点击上传图片</div>
          <div class="upload-sub">建议拍摄清晰的照片以便AI分析</div>
        </div>
        <image v-else :src="imageSrc" mode="aspectFit" class="preview-img"></image>
      </div>
      <div class="btn-row">
        <button class="btn-primary" @click="submitDiagnosis" :disabled="!imageSrc">提交诊断</button>
        <button class="btn-back" @click="step = 2">返回</button>
      </div>
    </div>

    <!-- Step 4: AI分析中 -->
    <div class="step-section" v-if="step === 4">
      <div class="loading-state">
        <div class="loading-icon">🔬</div>
        <div class="loading-text">AI 正在分析中...</div>
        <div class="loading-sub">请稍候，预计需要10-30秒</div>
      </div>
    </div>

    <!-- Step 5: 查看结果 -->
    <div class="step-section result" v-if="step === 5">
      <div class="severity-tag" :class="'severity-' + result.severity">
        {{ severityLabel }}
      </div>
      <div class="result-tags">
        <span class="tag" v-for="t in result.tags" :key="t">{{ t }}</span>
      </div>
      <div class="result-section">
        <div class="result-title">可能原因</div>
        <div class="result-list">
          <div v-for="(c, i) in result.causes" :key="i">{{ i + 1 }}. {{ c }}</div>
        </div>
      </div>
      <div class="result-section">
        <div class="result-title">建议</div>
        <div class="result-text">{{ result.suggestion }}</div>
      </div>
      <div class="btn-row">
        <button class="btn-primary" @click="saveResult">保存结果</button>
        <button class="btn-secondary" @click="reset">重新诊断</button>
      </div>
    </div>
  </div>
</template>

<script>
const STORAGE_KEYS = { PETS: 'pet_h5_pets' }

const DIAGNOSIS_TYPES = [
  { id: 'skin', icon: '🔴', name: '皮肤', desc: '瘙痒、红疹、掉毛等' },
  { id: 'eye', icon: '👁️', name: '眼睛', desc: '分泌物、充血、浑浊等' },
  { id: 'feces', icon: '💩', name: '排泄物', desc: '形态、颜色异常等' },
  { id: 'behavior', icon: '🌀', name: '行为', desc: '异常动作、姿态等' },
  { id: 'mouth', icon: '🦷', name: '口腔', desc: '牙龈、牙齿、口气等' },
  { id: 'ear', icon: '👂', name: '耳部', desc: '分泌物、瘙痒等' }
]

export default {
  data() {
    return {
      step: 1,
      pets: [],
      selectedPet: null,
      selectedType: null,
      types: DIAGNOSIS_TYPES,
      imageSrc: '',
      imageBase64: '',
      result: null
    }
  },
  computed: {
    severityLabel() {
      const labels = { green: '🟢 居家观察', yellow: '🟡 建议就医', red: '🔴 立即就医' }
      return labels[this.result?.severity] || ''
    }
  },
  onLoad() { this.loadPets() },
  methods: {
    loadPets() {
      try {
        const data = uni.getStorageSync(STORAGE_KEYS.PETS)
        this.pets = data ? JSON.parse(data) : []
      } catch (e) {}
    },
    selectPet(pet) {
      this.selectedPet = pet
      this.step = 2
    },
    selectType(type) {
      this.selectedType = type
      this.step = 3
    },
    goAddPet() {
      uni.navigateTo({ url: '/pages/add-pet/index' })
    },
    chooseImage() {
      uni.chooseImage({
        count: 1,
        sizeType: ['compressed'],
        sourceType: ['album', 'camera'],
        success: (res) => {
          this.imageSrc = res.tempFilePaths[0]
          // 读取为 base64
          const fileManager = uni.getFileSystemManager()
          fileManager.readFile({
            filePath: res.tempFilePaths[0],
            encoding: 'base64',
            success: (data) => {
              this.imageBase64 = 'data:image/jpeg;base64,' + data.data
            }
          })
        }
      })
    },
    submitDiagnosis() {
      if (!this.imageSrc) return
      this.step = 4
      
      // 模拟 AI 诊断（实际应调用后端API）
      setTimeout(() => {
        this.result = {
          severity: ['green', 'yellow', 'red'][Math.floor(Math.random() * 3)],
          tags: ['轻度瘙痒', '皮肤泛红'],
          causes: ['可能是轻微皮肤过敏', '建议观察2-3天'],
          suggestion: '保持皮肤清洁，避免抓挠。如持续不缓解，建议就医。'
        }
        this.step = 5
      }, 2000)
    },
    saveResult() {
      uni.showToast({ title: '已保存', icon: 'success' })
    },
    reset() {
      this.step = 1
      this.selectedPet = null
      this.selectedType = null
      this.imageSrc = ''
      this.imageBase64 = ''
      this.result = null
    }
  }
}
</script>

<style scoped>
.diagnosis-page { padding: 16px; }

.step-title { font-size: 20px; font-weight: 600; color: #333; margin-bottom: 20px; text-align: center; }

.pet-select-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }

.pet-select-card {
  background: #fff;
  border-radius: 16px;
  padding: 20px 12px;
  text-align: center;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}

.pet-select-card .pet-avatar { font-size: 40px; margin-bottom: 8px; }
.pet-select-card .pet-name { font-size: 14px; font-weight: 600; color: #333; }
.pet-select-card.empty { border: 2px dashed #ddd; }
.pet-select-card.empty .add-icon { font-size: 32px; color: #FF9500; }
.pet-select-card.empty .add-text { font-size: 12px; color: #FF9500; }

.type-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }

.type-card {
  background: #fff;
  border-radius: 12px;
  padding: 16px;
  text-align: center;
  border: 2px solid transparent;
}

.type-card .type-icon { font-size: 32px; margin-bottom: 8px; }
.type-card .type-name { font-size: 16px; font-weight: 600; color: #333; }
.type-card .type-desc { font-size: 12px; color: #999; margin-top: 4px; }

.upload-zone {
  background: #fff;
  border: 2px dashed #ddd;
  border-radius: 16px;
  padding: 40px;
  text-align: center;
  min-height: 200px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.upload-hint .upload-icon { font-size: 48px; margin-bottom: 12px; }
.upload-hint .upload-text { font-size: 16px; color: #333; margin-bottom: 8px; }
.upload-hint .upload-sub { font-size: 12px; color: #999; }

.preview-img { width: 100%; max-height: 300px; }

.btn-row { display: flex; gap: 12px; margin-top: 20px; }
.btn-primary {
  flex: 1;
  background: #FF9500;
  color: #fff;
  border: none;
  border-radius: 24px;
  padding: 14px;
  font-size: 16px;
}
.btn-secondary {
  flex: 1;
  background: #fff;
  color: #FF9500;
  border: 2px solid #FF9500;
  border-radius: 24px;
  padding: 14px;
  font-size: 16px;
}
.btn-back {
  width: 100%;
  background: #f5f5f5;
  color: #666;
  border: none;
  border-radius: 24px;
  padding: 14px;
  font-size: 14px;
  margin-top: 12px;
}

.loading-state { text-align: center; padding: 60px 20px; }
.loading-icon { font-size: 64px; margin-bottom: 20px; }
.loading-text { font-size: 18px; font-weight: 600; color: #333; }
.loading-sub { font-size: 14px; color: #999; margin-top: 8px; }

.result { background: #fff; border-radius: 16px; padding: 20px; }

.severity-tag { 
  display: inline-block;
  padding: 8px 16px;
  border-radius: 20px;
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 16px;
}
.severity-green { background: #E6F7E6; color: #52C41A; }
.severity-yellow { background: #FFFBE6; color: #FAAD14; }
.severity-red { background: #FFE6E6; color: #FF4D4F; }

.result-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 16px; }
.tag { background: #FFF3E0; color: #FF9500; padding: 4px 12px; border-radius: 12px; font-size: 12px; }

.result-section { margin-top: 16px; }
.result-title { font-size: 14px; font-weight: 600; color: #333; margin-bottom: 8px; }
.result-list { font-size: 14px; color: #666; line-height: 1.8; }
.result-text { font-size: 14px; color: #666; line-height: 1.8; }
</style>

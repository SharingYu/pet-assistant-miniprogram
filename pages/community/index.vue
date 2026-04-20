<template>
  <div class="community-page">
    <!-- Tab切换 -->
    <div class="feed-tabs">
      <div class="tab" :class="{ active: activeTab === 'hot' }" @click="switchTab('hot')">🔥 热门</div>
      <div class="tab" :class="{ active: activeTab === 'new' }" @click="switchTab('new')">✨ 最新</div>
    </div>

    <!-- 帖子列表 -->
    <div class="post-list">
      <div class="post-card" v-for="post in posts" :key="post.id" @click="viewPost(post)">
        <div class="post-header">
          <div class="post-avatar">{{ post.petType === 'dog' ? '🐕' : post.petType === 'cat' ? '🐱' : '🐰' }}</div>
          <div class="post-user">
            <div class="post-nickname">{{ post.nickname }}</div>
            <div class="post-pet">{{ post.petName }}</div>
          </div>
          <div class="post-time">{{ formatTime(post.createdAt) }}</div>
        </div>
        <div class="post-content">{{ post.content }}</div>
        <div class="post-images" v-if="post.images && post.images.length">
          <image v-for="(img, idx) in post.images" :key="idx" :src="img" mode="aspectFill" class="post-img"></image>
        </div>
        <div class="post-actions">
          <div class="action-item" @click.stop="likePost(post)">
            <span>{{ post.liked ? '❤️' : '🤍' }}</span>
            <span>{{ post.likes || 0 }}</span>
          </div>
          <div class="action-item" @click.stop="commentPost(post)">
            <span>💬</span>
            <span>{{ post.comments || 0 }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- 发帖按钮 -->
    <div class="fab" @click="showPostModal = true">+</div>
  </div>
</template>

<script>
const STORAGE_KEY = 'pet_h5_community_posts'

export default {
  data() {
    return {
      activeTab: 'hot',
      posts: [],
      showPostModal: false
    }
  },
  onLoad() { this.loadPosts() },
  onShow() { this.loadPosts() },
  methods: {
    loadPosts() {
      try {
        const data = uni.getStorageSync(STORAGE_KEY)
        this.posts = data ? JSON.parse(data) : this.getDefaultPosts()
        if (!data) {
          uni.setStorageSync(STORAGE_KEY, JSON.stringify(this.posts))
        }
      } catch (e) {
        this.posts = this.getDefaultPosts()
      }
    },
    getDefaultPosts() {
      return [
        { id: '1', nickname: '豆豆妈', petName: '豆豆 🐕', petType: 'dog', content: '今天带豆豆去打了疫苗，表现得很乖！', images: [], likes: 12, comments: 3, createdAt: Date.now() - 3600000 },
        { id: '2', nickname: '咪咪控', petName: '咪咪 🐱', petType: 'cat', content: '新买的猫爬架到了，猫咪超喜欢！', images: [], likes: 8, comments: 2, createdAt: Date.now() - 7200000 }
      ]
    },
    switchTab(tab) { this.activeTab = tab },
    formatTime(ts) {
      const diff = Date.now() - ts
      if (diff < 3600000) return Math.floor(diff / 60000) + '分钟前'
      if (diff < 86400000) return Math.floor(diff / 3600000) + '小时前'
      return Math.floor(diff / 86400000) + '天前'
    },
    likePost(post) {
      post.liked = !post.liked
      post.likes = (post.likes || 0) + (post.liked ? 1 : -1)
      uni.setStorageSync(STORAGE_KEY, JSON.stringify(this.posts))
    },
    viewPost(post) { uni.showToast({ title: '帖子详情', icon: 'none' }) },
    commentPost(post) { uni.showToast({ title: '评论功能', icon: 'none' }) }
  }
}
</script>

<style scoped>
.community-page { padding: 16px; padding-bottom: 80px; }

.feed-tabs { display: flex; gap: 20px; margin-bottom: 16px; }
.feed-tabs .tab { font-size: 16px; color: #999; padding-bottom: 4px; }
.feed-tabs .tab.active { color: #FF9500; font-weight: 600; border-bottom: 2px solid #FF9500; }

.post-card { background: #fff; border-radius: 16px; padding: 16px; margin-bottom: 12px; box-shadow: 0 2px 8px rgba(0,0,0,0.06); }

.post-header { display: flex; align-items: center; margin-bottom: 12px; }
.post-avatar { font-size: 32px; margin-right: 10px; }
.post-user { flex: 1; }
.post-nickname { font-size: 14px; font-weight: 600; color: #333; }
.post-pet { font-size: 12px; color: #999; }
.post-time { font-size: 12px; color: #999; }

.post-content { font-size: 14px; color: #333; line-height: 1.6; margin-bottom: 12px; }

.post-images { display: grid; grid-template-columns: repeat(3, 1fr); gap: 4px; margin-bottom: 12px; }
.post-img { width: 100%; height: 100px; border-radius: 8px; }

.post-actions { display: flex; gap: 20px; }
.action-item { display: flex; align-items: center; gap: 4px; font-size: 14px; color: #666; }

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

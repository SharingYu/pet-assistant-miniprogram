# 🐾 毛孩子健康助手 - 微信小程序版

> 基于 uni-app 构建的宠物健康+社交微信小程序

## 功能

- 🏠 **首页**: 宠物卡片管理、快捷入口
- 🔬 **AI诊断**: 看图诊断宠物健康问题（6种类型）
- 🌟 **社区**: 宠物主人分享交流
- ⏰ **提醒**: 健康提醒管理（疫苗、驱虫等）
- 🐾 **宠物档案**: 宠物信息管理

## 开发

### 环境要求
- Node.js >= 14
- npm >= 6

### 安装依赖
```bash
npm install
```

### 开发预览（微信小程序）
```bash
npm run dev:mp-weixin
```

然后用**微信开发者工具**导入 `dist/dev/mp-weixin` 目录预览。

### 发布前构建
```bash
npm run build:mp-weixin
```

构建产物在 `dist/build/mp-weixin`，用微信开发者工具打开并提交审核。

## 项目结构

```
├── pages/              # 页面
│   ├── home/          # 首页
│   ├── diagnosis/     # AI诊断
│   ├── community/     # 社区
│   ├── reminders/     # 提醒
│   ├── pet-detail/    # 宠物档案
│   └── add-pet/       # 添加宠物
├── App.vue            # 主入口
├── main.js            # 主入口JS
├── pages.json         # 页面路由配置
├── manifest.json      # 小程序配置
├── static/            # 静态资源
└── css/               # 样式文件
```

## 数据存储

本地数据使用 `uni.getStorageSync` / `uni.setStorageSync`，存储键名：
- `pet_h5_pets` - 宠物列表
- `pet_h5_reminders` - 提醒列表
- `pet_h5_community_posts` - 社区帖子

## 注意事项

1. **AppID**: 已在 manifest.json 中配置为 `wx3662d36a5d5a2f75`
2. **tabBar 图标**: 当前使用占位图标，生产环境请替换为 81x81 的 PNG 图标
3. **AI诊断**: 当前为模拟数据，实际使用需要接入真实 AI 服务
4. **HTTPS**: 微信小程序要求接口必须走 HTTPS

## License

MIT

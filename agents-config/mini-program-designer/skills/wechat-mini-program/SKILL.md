---
name: wechat-mini-program
description: 微信小程序 UI/UX 设计指南。当用户需要设计微信小程序时使用：页面布局、组件设计、WXML/WXSS、微信设计规范、小程序交互模式。
---

# 微信小程序设计技能

结合 Anthropic frontend-design 设计方法论 + 微信官方设计规范 + 小程序技术约束。

## 小程序设计核心原则

### 微信官方设计理念
- **友好高效**：重点突出、流程明确、减少等待
- **清晰明确**：导航清晰、层级合理、状态可见
- **统一稳定**：视觉风格统一、交互行为一致
- **便捷优雅**：操作顺手、反馈及时

### 设计 Token 系统
小屏优先（375px 基准），向上适配 414/390：
```css
:root {
  --page-bg: #f5f5f5;        /* 页面背景 */
  --card-bg: #ffffff;        /* 卡片背景 */
  --primary: /* 品牌主色 */;
  --text-primary: #1a1a1a;   /* 主文字 */
  --text-secondary: #666666; /* 次要文字 */
  --text-hint: #999999;      /* 提示文字 */
  --spacing-xs: 8rpx;
  --spacing-sm: 16rpx;
  --spacing-md: 24rpx;
  --spacing-lg: 32rpx;
  --spacing-xl: 48rpx;
  --radius-sm: 4rpx;
  --radius-md: 8rpx;
  --radius-lg: 16rpx;
  --font-title: 36rpx;
  --font-subtitle: 32rpx;
  --font-body: 28rpx;
  --font-caption: 24rpx;
}
```

### 导航模式
- **底部 TabBar**：2-5 个一级入口，图标 + 文字
- **顶部导航**：二级页返回 + 标题
- **分段器**：同类内容切换（不超 4 个）
- **舵式导航**：中间突出操作入口

### 常用组件清单
- 轮播图（swiper）— banner 展示
- 宫格（grid）— 功能入口
- 列表（list）— 内容列表
- 卡片（card）— 商品/内容
- 标签（tag）— 状态标记
- 搜索栏（search）— 搜索入口
- 弹窗（modal/action-sheet）— 操作确认
- 加载（loading）— 加载状态
- 空白页（empty）— 空状态

### 微信特有约束
- rpx 单位：1rpx = 屏幕宽度/750
- 组件封装：WXML + WXSS + JS + JSON
- 不支持 DOM 操作，用数据驱动
- 底部安全区适配：`env(safe-area-inset-bottom)`
- 顶部状态栏适配：`statusBarHeight`

### 页面类型与设计模板
1. **首页** — 搜索 + banner + 分类入口 + 推荐商品
2. **列表页** — 筛选 + 排序 + 商品/内容卡片
3. **详情页** — 图片轮播 + 信息 + 操作按钮
4. **个人中心** — 头像 + 功能列表
5. **表单页** — 输入项 + 提交按钮
6. **结果页** — 成功/失败状态 + 引导操作

### 交互规范
- 点击区域：最小 44×44 px（约 88rpx）
- 滑动删除：左滑露出操作按钮
- 下拉刷新：下拉触发刷新动画
- 上拉加载：触底自动加载更多
- 骨架屏：首屏用骨架屏替代 loading 转圈

### 设计交付物格式
对每个设计任务，产出至少：
1. **设计说明.md** — 设计思路、配色方案、页面结构
2. **原型文件** — HTML/CSS 预览页面（放在 prototype/ 目录）

## 设计灵感来源
日常关注：微信官方小程序、京东/拼多多小程序、星巴克小程序、麦当劳小程序、小红书小程序、Dior/Gucci 小程序等。

## 与 frontend-design 技能的配合
使用 frontend-design 的设计原则（字体选择、色彩、动效、空间构图）来提升小程序的设计层次，同时遵守微信小程序的技术和交互规范。

# My Body OS

个人体重、营养与力量训练管理 PWA。采用本地优先设计。

## 当前功能
- 体重记录与趋势图
- 腰围、体脂率记录
- 每日热量、蛋白质、碳水和脂肪记录
- 力量训练日志（动作、重量、组数、次数）
- IndexedDB 本地保存
- JSON 备份与恢复、CSV 导出
- PWA 安装与基础离线缓存

## 隐私说明
个人记录保存在当前设备浏览器的 IndexedDB 中，不会自动上传到本 GitHub 仓库或服务器。导出的备份文件包含个人健康信息，请妥善保管。清除浏览器网站数据可能导致记录丢失。

## 当前限制
- 当前版本尚未实现食物照片识别；请手动确认食物与分量后录入。
- 纯浏览器 PWA 无法直接读取 Apple HealthKit；自动同步需要原生 iOS 桥接。
- 营养目标由用户自行设置，不构成医疗建议。

## 部署
仓库已包含 GitHub Actions Pages 工作流（`.github/workflows/pages.yml`）。在仓库 Settings → Pages 中将 Build and deployment 的 Source 设为 **GitHub Actions**。之后推送到 `main` 分支会自动部署。
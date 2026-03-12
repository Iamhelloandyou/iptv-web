# IPTV Source Aggregator

一个简约的IPTV源抓取和播放网页。

## 功能

- 支持添加多个M3U源
- 自动解析频道列表
- 一键复制源地址
- 简化播放（跳转到外部播放器）

## 使用方法

1. 打开 `index.html`
2. 在输入框中添加M3U源URL（或使用默认源）
3. 点击"获取"解析频道
4. 点击频道名称复制播放地址

## 默认测试源

- 肥猫科技: `https://tvbox.biganmin.com/00`
- IPTV366: `https://pan666.net/iptv`

## 部署

```bash
# 1. 创建GitHub仓库后，克隆到本地
git clone https://github.com/YOUR_USERNAME/iptv-web.git
cd iptv-web

# 2. 推送代码
git add .
git commit -m "Initial commit"
git push origin main
```

## 在线访问

部署后在 `Settings` → `Pages` 中启用 GitHub Pages，选择 `main` 分支即可访问。

# 联通营业厅 · 安卓版（界面演示壳）

按 iOS 联通营业厅截图还原的简洁首页界面，Android 14/13/12 都能装。

## 界面结构
- 红色渐变头部：中国联通 / China unicom + 手机号
- 三张数据卡：剩余话费 336.19元 / 流量 524.57 GB / 语音 610 分钟
- 搜索条：搜索服务、套餐、业务
- 服务宫格：办理业务 / 话费查询 / 充话费 / 在线客服 / 套餐专区 / 宽带服务 / 积分商城 / 全部
- 底部导航：首页 / 服务 / 我的

数据为示例值，界面壳不做真实业务接口。

## 部署出 APK（GitHub Actions）

1. GitHub 新建 **Public** 仓库；
2. 把整个 `unicom-home` 文件夹传上去（**包含 `.github` 文件夹**，index.html 在仓库根目录）；
3. 打开仓库 **Actions** → **Build APK** → Run workflow；
4. 构建完到 **Artifacts** 下载 `unicom-home-apk`，传到安卓手机安装（允许「安装未知应用」）。

CI 用 macos-14 + Gradle 8.11 + AGP 8.7.3 构建，未签名 APK，主流机型直接装。

## 本地构建
```bash
cd android
gradle wrapper --gradle-version 8.11.1
cp ../index.html app/src/main/assets/
./gradlew :app:assembleRelease
# 产物：app/build/outputs/apk/release/app-release.apk
```

## 直接用网页版
`index.html` 双击/浏览器打开即可预览，或部署到任意静态托管。

# 创作工作台 1.0 源码原型

本地 Android WebView 应用，无网络权限。需要 Android Studio、JDK 17、Android SDK 35、Gradle 8.9（Android Gradle Plugin 8.7.3）。本压缩包不含 Gradle Wrapper、SDK 或已编译 APK。

## 构建
用 Android Studio 打开此目录，安装 SDK 35，配置 Gradle 8.9 后同步，选择 Build > Build APK(s)。也可在已安装 Gradle 8.9 的环境执行 `gradle :app:assembleDebug`。输出 app/build/outputs/apk/debug/app-debug.apk。首次构建需联网下载构建依赖；应用运行离线。

## 已实现
本地账户切换、账户独立维度与强调色、单/多选维度编辑、变量 {名称} 展开、提示词保存/搜索/复制/恢复、负面提示词保存、基础画布（图片/文字节点、平移、双指缩放、拖动、多画布）、JSON 备份恢复。

## 原型限制
未实现密码隔离、AI 生图、独立图片资产库、图片关联、复杂图层/撤销、自动备份。图片导入到画布并缩小至最长边 1000px；原型将数据保存在应用私有 SharedPreferences，适合少量数据，非大规模图片库。备份导出依赖 WebView 下载支持，部分设备可能不可用。未在真实 Android 设备编译或测试。卸载会删除本地数据。变量改名不会自动更新已有引用；已保存提示词保留展开快照。请勿用于唯一保存重要资料。

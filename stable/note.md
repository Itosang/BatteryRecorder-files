## 变更

### 记录器（Server）

- 新增澎湃超级岛支持
- 新增 Android 16+ 实时活动支持
- 新增状态栏更多数据显示
- 新增状态栏图标显示使用系统默认字体（非主题字体）
- 新增实时通知/悬浮窗自定义内容功能
- 新增实时通知/悬浮窗查看续航预测
- 新增悬浮窗大小设置
- 新增支持在设备未解锁时进行记录
- 修复某个极特殊系统实现中注册电量报警通知导致的崩溃
- 修复部分系统字体初始化不完整导致状态栏显示通知崩溃
- 修复息屏掉电百分比统计异常
- 修复澎湃 OS 状态栏图标显示
- 修复 OriginOS5 系统上通知崩溃
- 修复 ImGUI 悬浮窗大小更新延迟的问题
- 修复 ImGUI 悬浮窗内存泄露问题
- 修复 ColorOS 12-16 上的内存泄露
- 优化记录器自动重启逻辑，只在必要时重启

### 查看器（App）

- 新增更有表现力的全新 UI 并混合部分 COUI
- 新增满电电池容量预测
- 新增库仑计记录和基于库仑计的续航预测
- 新增单位自动校准
- 新增界面缩放、语言切换、隐藏最近任务设置
- 新增更多数据图表曲线
- 新增设置 Provider
- 解决国内 CDN 缓存导致收不到更新的问题
- 修复服务启动导致 App 崩溃
- 修复极其逆天的小众设备上的 Intent 跳转崩溃
- 修复无障碍模式悬浮窗无法使用
- 优化预测算法的噪声处理
- 优化一些文本

### 通用

- 校准分离串联双电芯与并联双电芯
- 解耦合续航预测模块，优化模型数据缓存
- 一些架构重构，部分性能优化
- 去除 X86 支持
- 修复大量内存泄漏可能
- 减少大量日志噪声

## Changes

### Recorder (Server)

- Added HyperOS island support
- Added support for Android 16+ Live Updates
- Added more status bar data displays
- Status bar icons now use the system default font instead of the theme font
- Added customizable content for real-time notifications and overlays
- Added battery life predictions to real-time notifications and overlays
- Added overlay size settings
- Added support for recording while the device is locked
- Fixed a crash when registering battery alerts on a rare system implementation
- Fixed notification crashes caused by incomplete system font initialization
- Fixed incorrect screen-off battery drain percentage statistics
- Fixed status bar icon display on HyperOS
- Fixed notification crashes on OriginOS 5
- Fixed delayed overlay size updates in ImGui overlays
- Fixed a memory leak in ImGui overlays
- Fixed a memory leak on ColorOS 12–16
- Improved automatic recorder restart logic so it restarts only when necessary

### Viewer (App)

- Added a refreshed UI with more expressive visuals and selected COUI components
- Added full-charge battery capacity prediction
- Added coulomb counting and coulomb-based battery life prediction
- Added automatic unit calibration
- Added settings for UI scaling, language, and hiding the app from recent tasks
- Added more chart data series
- Added a Settings Provider
- Fixed update checks failing because of stale domestic CDN caches
- Fixed an app crash when starting the service
- Fixed intent navigation crashes on a very small number of unusual devices
- Fixed overlays not working in Accessibility mode
- Improved noise handling in the prediction algorithm
- Improved some text

### General

- Improved calibration to distinguish series- and parallel-connected dual-cell batteries
- Decoupled the battery life prediction module and improved model data caching
- Refactored parts of the architecture and made some performance improvements
- Removed x86 support
- Fixed a large number of memory leaks may
- Reduced significant log noise

## 变更

### 续航预测

- 亮屏预测结合日常使用习惯、时段、温度和当前负载
- 息屏预测区分刚锁屏和长时间待机，减少短暂亮屏带来的波动
- 单应用预测根据历史误差，自动调整本地神经网络和统计模型的权重
- 优化满电容量估算，首页显示的容量（mAh）与预测来源保持一致
- 修复接通电源且电量已满时，剩余续航与满电续航不一致的问题

### 记录与历史

- 按时间分段最短为 30 分钟，设为 0 仍可关闭
- 分段时长计入息屏暂停时间，切换充放电状态后上一段只算到末次采样
- 仅清理满足所有已选条件的记录
- 清理和导入时跳过正在写入的记录，防止误删或覆盖
- 修复历史列表分页异常和「导出全部」遗漏记录的问题
- 详情页的总电量变化改按首尾电量差计算
- 修复切换记录时图表残留旧数据、双指平移中断的问题

### 界面与兼容性

- Android 12 及以上可在「主题设置」中选择 AOSP、ChatGPT 或 BatteryRecorder 页面切换动画
- 更新应用内图标，「关于」移至首页顶栏，「刷新数据」移至「更多」菜单
- 优化电池状态校准、设置滑块和高负载应用选择列表
- 统一首页和历史记录中放电功率的正负号
- 优化预测缓存，修复通知和悬浮窗中续航预测刷新不及时的问题
- 修复重复打开同一页面时可能出现的崩溃
- 修复部分 ColorOS 17 和 OxygenOS 17 设备的状态栏刷新问题

## Changes

### Battery life estimates

- Screen-on estimates use daily habits, time of day, temperature and load
- Standby estimates account for brief wake-ups and long idle periods
- Per-app estimates blend on-device neural and statistical models based on past errors
- The home screen shows the full capacity in mAh used for battery life estimates
- Fixed mismatched estimates at full charge while plugged in

### Recording and history

- Timed segments now have a 30-minute minimum and can still be disabled by setting the duration to 0
- Screen-off pauses count toward segment duration, and a change in charging status ends the previous segment at its last sample
- Cleanup only deletes records that match all selected conditions
- Cleanup and imports now protect active records from deletion or overwriting
- Fixed pagination issues and missing records in “Export all”
- Record details now show the net change in battery level so fluctuations are not counted twice
- Fixed stale charts when switching records and interruptions to two-finger panning in full screen

### Interface and compatibility

- Choose AOSP, ChatGPT or BatteryRecorder page transitions in Theme settings on Android 12 and later
- Updated in-app icons, moved “About” to the home toolbar and moved “Refresh data” to the “More” menu
- Improved the battery status calibration dialog, settings sliders and the “Exclude high-load apps” list
- Fixed inconsistent signs for discharge power on the home screen and in history
- Improved caching and fixed stale battery life estimates in notifications and overlays
- Fixed a possible crash when reopening the same screen
- Fixed status bar readings that stopped updating on some ColorOS 17 and OxygenOS 17 devices

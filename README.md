# 汽水音乐自动看广告领取VIP

当前适用 app 版本：`19.1.1`，持续更新....

### 安装运行环境
1. 安装 Python 3
2. 安装依赖库
```bash
# Windows
pip install -r requirements.txt

# Mac
pip3 install -r requirements.txt
```

### 安卓手机打开ADB调试
1. 设置页面，找到 「设置」 >「开发者选项」。
2. 开启以下开关：
   - USB 调试（必须开启）
   - USB 调试（安全设置） 或 允许模拟点击
3. 通过数据线把手机连接到电脑，手机弹窗勾选允许调试。


### 一键启动
- Windows：双击 `windows启动.bat`
- Mac：在仓库根目录运行 `python3 run`

按提示输入数字后回车：
- `1` 汽水音乐 看广告领 VIP
- `2` 抖音商城 看广告视频
- `3` 抖音商城 天天拆红包

脚本结束后回到菜单，可以接着选别的；Mac 上在菜单里输入 `q` 退出。

### 开始使用
1. 手机打开 汽水音乐，进入看广告领时长页面（保持屏幕常亮）。
2. 在命令行运行
```bash
# Windows（也可以双击 windows启动.bat 选 1）
python qishui_script.py

# Mac（也可以 python3 run 选 1）
python3 qishui_script.py
```
3. 控制台显示 `✅ OCR 已就绪` 后，脚本开始自动运行。




## 抖音商城看广告领金币

Windows 双击 `windows启动.bat`、Mac 运行 `python3 run`，选 2 看广告视频、选 3 天天拆红包。也可以直接运行：

```bash
# Windows
python douyin_store\script_activity.py
python douyin_store\script_red.py

# Mac
python3 douyin_store/script_activity.py
python3 douyin_store/script_red.py
```

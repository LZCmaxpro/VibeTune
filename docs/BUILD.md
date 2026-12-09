# 手工构建步骤

本项目不用 Gradle，也不依赖 Android Studio。全部靠 SDK 自带的命令行工具，一台装了 JDK 17 的机器就能出包。

## 依赖

- JDK 17（`javac` 需支持 `-source 11 -target 11`）
- Android SDK：`build-tools;34.0.0`、`platforms;android-34`
- 可选：`zip`（追加 assets / 原生库时用）

## 源码结构

```
app/src/main/AndroidManifest.xml
app/src/main/java/com/lzc/vibetune/
    MainActivity.java    界面与全部交互
    Vib.java             振动封装（VibratorManager / VibrationEffect）
    AudioKit.java        音频读取、Visualizer、实时捕获
    WaveView.java        波形绘制
    Glass.java           卡片 / 圆角 / 壁纸等基础视觉
    LiquidGlass.java     液态玻璃：背景、玻璃绘制、浮球、自定义背景
    Lens.java            AGSL 透镜着色器与降级逻辑
app/src/main/res/        图标、头像、收款码
build.sh                 一键构建脚本
debug.keystore           内置调试签名（口令 android）
```

## 构建

```bash
export JAVA_HOME=/path/to/jdk-17
export PATH=$JAVA_HOME/bin:$PATH

SDK=/path/to/android-sdk
BT=$SDK/build-tools/34.0.0
PLATFORM=$SDK/platforms/android-34/android.jar

# 1. 编译资源
$BT/aapt2 compile --dir app/src/main/res -o build/res.zip

# 2. 链接资源 + 生成 R.java
$BT/aapt2 link -o build/base.apk \
  -I $PLATFORM \
  --manifest app/src/main/AndroidManifest.xml \
  --java build/gen \
  --min-sdk-version 24 --target-sdk-version 34 \
  build/res.zip

# 3. 编译 Java
javac -source 11 -target 11 -encoding UTF-8 \
  -bootclasspath $PLATFORM \
  -d build/classes \
  build/gen/**/*.java app/src/main/java/com/lzc/vibetune/*.java

# 4. 转 dex
$BT/d8 --min-api 24 --lib $PLATFORM --output build/dex build/classes/**/*.class

# 5. 合成 APK
cd build/dex && zip -q ../base.apk classes.dex && cd ../..

# 6. 对齐 + 签名
$BT/zipalign -p 4 build/base.apk build/aligned.apk
$BT/apksigner sign --ks debug.keystore --ks-pass pass:android \
  --out dist/VibeTune-v1.2.0.apk build/aligned.apk

# 7. 校验
$BT/apksigner verify --print-certs dist/VibeTune-v1.2.0.apk
$BT/zipalign -c 4 dist/VibeTune-v1.2.0.apk
```

仓库内已有 `build.sh`，把 `SDK` 与 `JAVA_HOME` 改成本机路径后直接 `bash build.sh` 即可，输出在 `dist/`。

## 签名说明

公开发布的包使用仓库内的 `debug.keystore`（别名 `vibetune`，口令 `android`）。这不是为了安全，而是为了让所有版本能互相覆盖升级：换了签名，用户就必须先卸载再装，历史设置会丢。

如果自行编译并想继续覆盖安装，请直接使用这个 keystore，不要另生成。

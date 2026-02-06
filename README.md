# Flutter Application 1 — Namer App

一个基于 Flutter 的随机英文单词对生成器应用，点击按钮即可生成新的单词组合。

## 技术栈

- Flutter SDK ^3.10.4
- Dart
- Provider（状态管理）
- english_words（单词生成）

## 环境准备

### 1. 安装 Flutter SDK

前往 [Flutter 官方安装指南](https://docs.flutter.dev/get-started/install) 根据你的操作系统完成安装。

安装完成后，运行以下命令检查环境是否就绪：

```bash
flutter doctor
```

确保输出中没有严重错误（特别是 Flutter、Dart、以及你目标平台对应的工具链）。

### 2. 安装依赖

在项目根目录下执行：

```bash
flutter pub get
```

## 启动项目

### Windows 桌面端

```bash
flutter run -d windows
```

### Chrome 浏览器（Web）

```bash
flutter run -d chrome
```

### Android 模拟器 / 真机

确保已连接设备或启动了模拟器，然后执行：

```bash
# 使用设备 ID 启动（通过 flutter devices 查看）
flutter run -d emulator-5554
```

### iOS 模拟器（仅 macOS）

```bash
flutter run -d ios
```

### 查看所有可用设备

```bash
flutter devices
```

然后使用对应的设备 ID 启动：

```bash
flutter run -d <设备ID>
```

## 项目结构

```
lib/
└── main.dart        # 应用入口及全部页面逻辑
```

- `MyApp` — 应用根组件，配置主题和 Provider
- `MyAppState` — 使用 ChangeNotifier 管理当前单词对状态
- `MyHomePage` — 主页面，展示单词卡片和"Next"按钮
- `BigCard` — 单词卡片组件，带有主题色背景

## 构建发布包

```bash
# Android APK
flutter build apk

# Web
flutter build web

# Windows
flutter build windows
```

构建产物位于 `build/` 目录下。

## 常用命令速查

| 命令 | 说明 |
|------|------|
| `flutter pub get` | 安装依赖 |
| `flutter run` | 启动应用（默认设备） |
| `flutter devices` | 列出可用设备 |
| `flutter doctor` | 检查开发环境 |
| `flutter clean` | 清理构建缓存 |
| `flutter test` | 运行测试 |
| `flutter build apk` | 构建 Android APK |
| `flutter build web` | 构建 Web 版本 |

## 参考资料

- [Flutter 官方文档](https://docs.flutter.dev/)
- [Flutter 第一个应用教程](https://docs.flutter.dev/get-started/codelab)
- [Flutter Cookbook](https://docs.flutter.dev/cookbook)
- [Provider 包文档](https://pub.dev/packages/provider)

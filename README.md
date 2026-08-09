# 高德地图 Android SDK 离线归档

> 高德地图 Android 端各 SDK 模块的离线归档仓库，用于本地构建与依赖管理。

本仓库收录了高德地图（AMap / AutoNavi）Android SDK 三个常用组合包，覆盖 **3D 地图、导航、搜索、定位** 四大核心模块。

## 📦 包内容概览

| 目录 | 模块组成 | 版本 | 文件 | 大小 |
|------|----------|------|------|------|
| `AMap3DMap_AMapNavi_AMapSearch_AMapLocation/` | 3D 地图 + 导航 + 搜索 + 定位 | 地图 11.2.000 / 导航 11.2.000 / 搜索 9.8.0 / 定位 11.2.000 | `.zip` | 62 MB |
| `AMap3DMap_AMapSearch_AMapLocation/` | 3D 地图 + 搜索 + 定位 | 地图 11.2.000 / 搜索 9.8.0 / 定位 11.2.000 | `.aar` | 28 MB |
| `AMapLocation/` | 定位 | 定位 11.2.000 | `.aar` | 2.7 MB |

> 构建日期：**2026-06-03**

## 📂 目录结构

```
AMap-Android-SDK/
├── README.md
├── AMap3DMap_AMapNavi_AMapSearch_AMapLocation/
│   └── AMap3DMap_11.2.000_AMapNavi_11.2.000_AMapSearch_9.8.0_AMapLocation_11.2.000_20260603.zip
├── AMap3DMap_AMapSearch_AMapLocation/
│   └── AMap3DMap_11.2.000_AMapSearch_9.8.0_AMapLocation_11.2.000_20260603.aar
└── AMapLocation/
    └── AMapLocation_11.2.000_20260603.aar
```

## 🔧 模块说明

### 1. AMap3DMap（3D 地图） v11.2.000
- 3D 地图渲染引擎，支持矢量地图、地形图、卫星图
- 支持手势操作、覆盖物（Marker / Polyline / Polygon / Circle / GroundOverlay / Arc）
- 支持自定义地图样式（`map_custom`）
- 包含离线地图与基础定位组件
- 支持架构：`arm64-v8a`、`armeabi-v7a`

### 2. AMapNavi（导航） v11.2.000
- 驾车 / 步行导航引擎，支持实时路况与多路线规划
- 内置导航 UI（`AMapNaviView`），支持 3D 实景路口放大图（`cross`）
- 含 TTS 语音播报、电子狗（`eyrie`）、鹰眼（`eagle_eye`）等资源
- 依赖 3D 地图引擎

### 3. AMapSearch（搜索） v9.8.0
- POI 搜索、关键词 / 周边 / 多边形搜索
- 地理编码与逆地理编码
- 路径规划（驾车 / 公交 / 步行 / 骑行）
- 天气、交通态势、道路况等查询

### 4. AMapLocation（定位） v11.2.000
- 高精度 / 低功耗 / 仅设备三种定位模式
- 支持室内定位、Wi-Fi / 基站辅助定位
- 包含 RF 随机森林定位模型（`assets/model/RF/`）

## 🚀 集成方式（Gradle）

1. 将 `.aar` 或解压后的 `.zip` 放入项目 `app/libs/` 目录
2. 在 `app/build.gradle` 中添加依赖：

```gradle
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.aar', '*.jar'])
}
```

3. 在 `AndroidManifest.xml` 中声明所需权限（网络、定位等），并在应用初始化时申请定位权限
4. 在 `Application` 中初始化：`AMapLocationClient.updatePrivacyShow(...)`、`AMapLocationClient.updatePrivacyAgree(...)`（合规要求）

## ⚠️ 许可声明

- 本仓库内容为**高德开放平台官方发布**的 Android SDK 二进制归档，仅用于**学习研究、离线备份与内部构建**。
- 高德地图 SDK 为商业授权软件，请遵守 [高德地图开放平台服务条款](https://lbs.amap.com/) 及 SDK 授权协议；商业用途请前往高德开放平台申请正式授权。
- 如需最新版本，请访问 [高德开放平台 - 下载中心](https://lbs.amap.com/api/android-sdk/download)。

## 📜 版权

高德地图 SDK 版权归 **高德软件有限公司（AutoNavi）** 所有。

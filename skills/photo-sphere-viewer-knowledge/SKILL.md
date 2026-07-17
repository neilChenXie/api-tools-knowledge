---
name: photo-sphere-viewer-knowledge
description: 每当你的回答涉及 Photo Sphere Viewer 的具体事实时，请暂停并查阅此技能。涵盖范围包括：安装、配置、API 参考、插件系统、适配器、事件系统、导航栏自定义等。任何时候你原本会依赖记忆来提供 Photo Sphere Viewer 细节，请在此处核实——你的训练数据可能已过时或有误。
---

# Photo Sphere Viewer 知识库

用于在网页中展示和浏览 360° 全景图的 JavaScript 库，基于 Three.js 构建。

---

## 核心原则

1. **先查文档再回答** —— 涉及 Photo Sphere Viewer 的任何问题时，**必须**先查阅官方文档获取最新信息，不得仅凭训练数据作答
2. **任何结论均需验证** —— 所有涉及 API 用法、配置选项、事件名称、插件功能等结论，**必须**通过官方文档链接进行验证
3. **区分层次** —— 区分 Core（核心）、Adapter（适配器）、Plugin（插件）三层架构
4. **标注出处** —— 始终附上具体官方文档 URL（精确到类/方法/类型页面）
5. **用对资源** —— 安装/基础用法查阅 Guide（https://photo-sphere-viewer.js.org/guide/），API 细节查阅 Reference（https://photo-sphere-viewer.js.org/api/modules.html）

---

## 问题路由

| 问题类型 | 优先查阅的资源 |
|----------|---------------|
| 安装、快速开始、配置、方法、事件、导航栏、样式、适配器、框架集成 | https://photo-sphere-viewer.js.org/guide/ |
| API 类、接口、类型、方法签名、参数详情 | https://photo-sphere-viewer.js.org/api/modules.html |
| 特定类/方法（如 Viewer、setPanorama） | 对应 API 子页面（见下方各章节链接） |
| 插件功能、NPM 包名 | 对应插件 API 页面（见下方插件表格） |
| 适配器格式支持 | 对应适配器 API 页面（见下方适配器表格） |
| 最新动态、版本更新 | https://photo-sphere-viewer.js.org/guide/changelog.html |

---

## 回答工作流

1. **识别问题** —— 判断属于哪个类别（安装/配置/API/插件/事件/适配器）
2. **路由资源** —— 根据问题类型选择对应的官方文档页面
3. **查阅验证** —— 打开对应文档页面，核实具体 API 签名、选项名称、返回值等细节
4. **给出答案** —— 附带精确的官方文档源链接
5. **若仍不确定** —— 引导用户去官方文档：「最新信息请参见 [URL]」

---

## 快速链接

| 资源 | 链接 |
|------|------|
| 主站 | https://photo-sphere-viewer.js.org/ |
| API 参考 | https://photo-sphere-viewer.js.org/api/modules.html |
| 指南 (Guide) | https://photo-sphere-viewer.js.org/guide/ |
| 插件列表 | https://photo-sphere-viewer.js.org/plugins/ |
| 示例 (Demos) | https://photo-sphere-viewer.js.org/demos/ |
| 在线沙盒 | https://photo-sphere-viewer.js.org/playground.html |
| GitHub | https://github.com/mistic100/Photo-Sphere-Viewer |

---

## 安装

### NPM / Yarn

```bash
npm install @photo-sphere-viewer/core
# 或
yarn add @photo-sphere-viewer/core
```

### CDN (jsDelivr)

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@photo-sphere-viewer/core/index.min.css" />

<script type="importmap">
{
    "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three/build/three.module.js",
        "@photo-sphere-viewer/core": "https://cdn.jsdelivr.net/npm/@photo-sphere-viewer/core/index.module.js"
    }
}
</script>
```

### 依赖

- **Three.js** — 唯一的硬依赖

---

## 快速开始

```html
<div id="viewer" style="width: 100vw; height: 100vh;"></div>

<script type="module">
import { Viewer } from '@photo-sphere-viewer/core';

const viewer = new Viewer({
    container: document.querySelector('#viewer'),
    panorama: 'path/to/panorama.jpg',
});
</script>
```

> `panorama` 必须是[等距矩形投影 (equirectangular projection)](https://en.wikipedia.org/wiki/Equirectangular_projection) 图像。裁剪后的全景图需提供裁剪数据。

---

## 架构概览

Photo Sphere Viewer 采用三层架构：

```
Core (核心) ─── Adapter (适配器) ─── Plugin (插件)
```

### Core（核心模块）

**NPM 包：** `@photo-sphere-viewer/core`

**API 文档：** https://photo-sphere-viewer.js.org/api/modules/Core.html

#### 核心类

| 类 | 说明 | 文档 |
|----|------|------|
| `Viewer` | 全景查看器主控制器 | https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html |
| `AbstractAdapter` | 适配器基类 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.AbstractAdapter.html) |
| `AbstractPlugin` | 插件基类 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.AbstractPlugin.html) |
| `AbstractConfigurablePlugin` | 可配置插件基类 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.AbstractConfigurablePlugin.html) |
| `AbstractComponent` | UI 组件基类 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.AbstractComponent.html) |
| `AbstractButton` | 导航栏按钮基类 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.AbstractButton.html) |
| `EquirectangularAdapter` | 默认等距矩形适配器 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.EquirectangularAdapter.html) |
| `PSVError` | 错误类 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.PSVError.html) |
| `TypedEvent` | 类型化事件类 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.TypedEvent.html) |

#### 核心接口

| 接口 | 说明 | 文档 |
|------|------|------|
| `ViewerState` | 查看器状态 | [文档](https://photo-sphere-viewer.js.org/api/interfaces/Core.ViewerState.html) |
| `Renderer` | 渲染器接口 | [文档](https://photo-sphere-viewer.js.org/api/interfaces/Core.Renderer.html) |
| `Navbar` | 导航栏接口 | [文档](https://photo-sphere-viewer.js.org/api/interfaces/Core.Navbar.html) |
| `Panel` | 侧边面板接口 | [文档](https://photo-sphere-viewer.js.org/api/interfaces/Core.Panel.html) |
| `Notification` | 通知接口 | [文档](https://photo-sphere-viewer.js.org/api/interfaces/Core.Notification.html) |
| `Overlay` | 覆盖层接口 | [文档](https://photo-sphere-viewer.js.org/api/interfaces/Core.Overlay.html) |
| `Tooltip` | 提示框接口 | [文档](https://photo-sphere-viewer.js.org/api/interfaces/Core.Tooltip.html) |
| `Loader` | 加载器接口 | [文档](https://photo-sphere-viewer.js.org/api/interfaces/Core.Loader.html) |
| `DataHelper` | 数据处理接口 | [文档](https://photo-sphere-viewer.js.org/api/interfaces/Core.DataHelper.html) |
| `TextureLoader` | 纹理加载接口 | [文档](https://photo-sphere-viewer.js.org/api/interfaces/Core.TextureLoader.html) |

#### 核心命名空间

| 命名空间 | 说明 | 文档 |
|----------|------|------|
| `CONSTANTS` | 常量 | [文档](https://photo-sphere-viewer.js.org/api/modules/Core.CONSTANTS.html) |
| `events` | 事件系统 | [文档](https://photo-sphere-viewer.js.org/api/modules/Core.events.html) |
| `utils` | 工具函数 | [文档](https://photo-sphere-viewer.js.org/api/modules/Core.utils.html) |

#### 核心变量

| 变量 | 说明 | 文档 |
|------|------|------|
| `VERSION` | 版本号 | [文档](https://photo-sphere-viewer.js.org/api/variables/Core.VERSION.html) |
| `DEFAULTS` | 默认配置 | [文档](https://photo-sphere-viewer.js.org/api/variables/Core.DEFAULTS.html) |
| `SYSTEM` | 系统信息 | [文档](https://photo-sphere-viewer.js.org/api/variables/Core.SYSTEM.html) |
| `Cache` | 缓存 | [文档](https://photo-sphere-viewer.js.org/api/variables/Core.Cache.html) |

---

### Viewer 类 — 主要方法

**文档：** https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html

#### 构造

```ts
new Viewer(config: ViewerConfig): Viewer
```

#### 配置选项 (ViewerConfig)

| 选项 | 类型 | 说明 |
|------|------|------|
| `container` | `HTMLElement` | **必填** 容器元素 |
| `panorama` | `any` | **必填** 全景图路径或对象 |
| `caption` | `string` | 全景图标题 |
| `description` | `string` | 全景图描述 |
| `defaultYaw` | `number` | 初始水平角度 (弧度) |
| `defaultPitch` | `number` | 初始垂直角度 (弧度) |
| `defaultZoomLvl` | `number` | 初始缩放级别 |
| `minFov` / `maxFov` | `number` | 最小/最大视场角 (1-120) |
| `fisheye` | `boolean \| number` | 鱼眼效果 |
| `moveSpeed` | `number` | 移动速度 |
| `zoomSpeed` | `number` | 缩放速度 |
| `moveInertia` | `number` | 移动惯性 |
| `mousewheel` | `boolean` | 鼠标滚轮缩放 |
| `touchmoveTwoFingers` | `boolean` | 双指触摸移动 |
| `sphereCorrection` | `SphereCorrection` | 球体校正 (roll/pitch/yaw) |
| `navbar` | `NavbarConfig` | 导航栏配置 |
| `keyboard` | `boolean` | 键盘控制 |
| `lang` | `object` | 语言/文本 |
| `loadingImg` / `loadingTxt` | `string` | 加载画面 |
| `size` | `CssSize` | 尺寸 |
| `canvasBackground` | `string` | 画布背景色 |
| `rendererParameters` | `object` | Three.js 渲染器参数 |

#### 主要方法

| 方法 | 说明 | 文档 |
|------|------|------|
| `setPanorama(path, options?)` | 加载新全景图 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#setPanorama) |
| `animate(options)` | 平滑旋转/缩放动画 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#animate) |
| `rotate(position)` | 旋转到指定位置 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#rotate) |
| `zoom(level)` | 缩放到指定级别 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#zoom) |
| `zoomIn(step?)` | 放大 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#zoomIn) |
| `zoomOut(step?)` | 缩小 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#zoomOut) |
| `getPosition()` | 获取当前相机位置 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#getPosition) |
| `getZoomLevel()` | 获取当前缩放级别 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#getZoomLevel) |
| `getSize()` | 获取查看器尺寸 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#getSize) |
| `resize(size)` | 调整查看器尺寸 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#resize) |
| `autoSize()` | 自动适应尺寸 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#autoSize) |
| `getPlugin(pluginId)` | 获取插件实例 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#getPlugin) |
| `setOption(option, value)` | 更新单个选项 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#setOption) |
| `setOptions(options)` | 批量更新选项 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#setOptions) |
| `stopAnimation()` | 停止动画 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#stopAnimation) |
| `destroy()` | 销毁查看器 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#destroy) |
| `enterFullscreen()` | 进入全屏 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#enterFullscreen) |
| `exitFullscreen()` | 退出全屏 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#exitFullscreen) |
| `toggleFullscreen()` | 切换全屏 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#toggleFullscreen) |
| `isFullscreenEnabled()` | 是否全屏 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#isFullscreenEnabled) |
| `showError(message)` | 显示错误信息 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#showError) |
| `hideError()` | 隐藏错误信息 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#hideError) |
| `createTooltip(config)` | 创建提示框 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#createTooltip) |
| `setCursor(cursor)` | 更改鼠标光标 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#setCursor) |
| `needsUpdate()` | 请求重新渲染 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#needsUpdate) |
| `needsContinuousUpdate(enabled)` | 请求持续渲染 (视频) | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#needsContinuousUpdate) |
| `startKeyboardControl()` | 启用键盘控制 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#startKeyboardControl) |
| `stopKeyboardControl()` | 禁用键盘控制 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#stopKeyboardControl) |
| `observeObjects(key)` | 订阅 Three.js 对象事件 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#observeObjects) |
| `unobserveObjects(key)` | 取消订阅对象事件 | [文档](https://photo-sphere-viewer.js.org/api/classes/Core.Viewer.html#unobserveObjects) |

---

### Adapter（适配器）

适配器用于加载不同格式的全景图。

| 适配器 | NPM 包 | 说明 | 文档 |
|--------|--------|------|------|
| Equirectangular | `(core 内置)` | 标准等距矩形全景图（默认） | [API](https://photo-sphere-viewer.js.org/api/classes/Core.EquirectangularAdapter.html) |
| Cubemap | `@photo-sphere-viewer/cubemap-adapter` | 立方体贴图 | [API](https://photo-sphere-viewer.js.org/api/modules/CubemapAdapter.html) |
| CubemapTiles | `@photo-sphere-viewer/cubemap-tiles-adapter` | 分块立方体贴图 | [API](https://photo-sphere-viewer.js.org/api/modules/CubemapTilesAdapter.html) |
| CubemapVideo | `@photo-sphere-viewer/cubemap-video-adapter` | 立方体视频 | [API](https://photo-sphere-viewer.js.org/api/modules/CubemapVideoAdapter.html) |
| DualFisheye | `(core 内置)` | 双鱼眼全景 | [API](https://photo-sphere-viewer.js.org/api/modules/DualFisheyeAdapter.html) |
| EquirectangularTiles | `@photo-sphere-viewer/equirectangular-tiles-adapter` | 分块等距矩形 | [API](https://photo-sphere-viewer.js.org/api/modules/EquirectangularTilesAdapter.html) |
| EquirectangularVideo | `@photo-sphere-viewer/equirectangular-video-adapter` | 等距矩形视频 | [API](https://photo-sphere-viewer.js.org/api/modules/EquirectangularVideoAdapter.html) |

---

### Plugin（插件）

插件为查看器添加额外功能。

| 插件 | NPM 包 | 说明 | 文档 |
|------|--------|------|------|
| Autorotate | `@photo-sphere-viewer/autorotate-plugin` | 自动旋转 | [API](https://photo-sphere-viewer.js.org/api/modules/AutorotatePlugin.html) |
| Compass | `@photo-sphere-viewer/compass-plugin` | 指南针 | [API](https://photo-sphere-viewer.js.org/api/modules/CompassPlugin.html) |
| Gallery | `@photo-sphere-viewer/gallery-plugin` | 画廊/缩略图导航 | [API](https://photo-sphere-viewer.js.org/api/modules/GalleryPlugin.html) |
| Gyroscope | `@photo-sphere-viewer/gyroscope-plugin` | 陀螺仪（移动端） | [API](https://photo-sphere-viewer.js.org/api/modules/GyroscopePlugin.html) |
| Map | `@photo-sphere-viewer/map-plugin` | 地图导航 | [API](https://photo-sphere-viewer.js.org/api/modules/MapPlugin.html) |
| Markers | `@photo-sphere-viewer/markers-plugin` | 标记系统（文字/图片/视频） | [API](https://photo-sphere-viewer.js.org/api/modules/MarkersPlugin.html) |
| Overlays | `@photo-sphere-viewer/overlays-plugin` | 覆盖层 | [API](https://photo-sphere-viewer.js.org/api/modules/OverlaysPlugin.html) |
| Plan | `@photo-sphere-viewer/plan-plugin` | 平面图 | [API](https://photo-sphere-viewer.js.org/api/modules/PlanPlugin.html) |
| Resolution | `@photo-sphere-viewer/resolution-plugin` | 分辨率切换 | [API](https://photo-sphere-viewer.js.org/api/modules/ResolutionPlugin.html) |
| Settings | `@photo-sphere-viewer/settings-plugin` | 设置面板 | [API](https://photo-sphere-viewer.js.org/api/modules/SettingsPlugin.html) |
| Stereo | `@photo-sphere-viewer/stereo-plugin` | 立体/VR 模式 | [API](https://photo-sphere-viewer.js.org/api/modules/StereoPlugin.html) |
| Video | `@photo-sphere-viewer/video-plugin` | 视频控制 | [API](https://photo-sphere-viewer.js.org/api/modules/VideoPlugin.html) |
| VirtualTour | `@photo-sphere-viewer/virtual-tour-plugin` | 虚拟导览/场景切换 | [API](https://photo-sphere-viewer.js.org/api/modules/VirtualTourPlugin.html) |
| VisibleRange | `@photo-sphere-viewer/visible-range-plugin` | 可见范围限制 | [API](https://photo-sphere-viewer.js.org/api/modules/VisibleRangePlugin.html) |

---

## 关键类型定义

| 类型 | 说明 | 文档 |
|------|------|------|
| `ViewerConfig` | 查看器完整配置 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.ViewerConfig.html) |
| `UpdatableViewerConfig` | 可动态更新的配置 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.UpdatableViewerConfig.html) |
| `AnimateOptions` | 动画选项 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.AnimateOptions.html) |
| `PanoramaOptions` | 全景图加载选项 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.PanoramaOptions.html) |
| `Position` | 位置 (yaw, pitch) | [文档](https://photo-sphere-viewer.js.org/api/types/Core.Position.html) |
| `ExtendedPosition` | 扩展位置 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.ExtendedPosition.html) |
| `SphericalPosition` | 球面坐标 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.SphericalPosition.html) |
| `Point` | 二维坐标 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.Point.html) |
| `Size` | 尺寸 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.Size.html) |
| `CssSize` | CSS 尺寸 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.CssSize.html) |
| `SphereCorrection` | 球体校正 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.SphereCorrection.html) |
| `TooltipConfig` | 提示框配置 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.TooltipConfig.html) |
| `TooltipPosition` | 提示框位置 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.TooltipPosition.html) |
| `ClickData` | 点击事件数据 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.ClickData.html) |
| `PanoramaPosition` | 全景图位置 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.PanoramaPosition.html) |
| `PanoData` | 全景图元数据 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.PanoData.html) |
| `PanoDataProvider` | 全景图元数据提供者 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.PanoDataProvider.html) |
| `TransitionOptions` | 过渡动画选项 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.TransitionOptions.html) |
| `TextureData` | 纹理数据 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.TextureData.html) |
| `CustomRenderer` | 自定义渲染器 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.CustomRenderer.html) |
| `PluginConstructor` | 插件构造器 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.PluginConstructor.html) |
| `AdapterConstructor` | 适配器构造器 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.AdapterConstructor.html) |
| `ButtonConfig` | 按钮配置 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.ButtonConfig.html) |
| `NavbarCustomButton` | 自定义导航栏按钮 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.NavbarCustomButton.html) |
| `NotificationConfig` | 通知配置 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.NotificationConfig.html) |
| `OverlayConfig` | 覆盖层配置 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.OverlayConfig.html) |
| `PanelConfig` | 面板配置 | [文档](https://photo-sphere-viewer.js.org/api/types/Core.PanelConfig.html) |

---

## 事件 (events 命名空间)

**文档：** https://photo-sphere-viewer.js.org/api/modules/Core.events.html

Viewer 通过 `TypedEventTarget` 接口派发事件，支持 `addEventListener` / `removeEventListener`。

主要事件类型包括：全景图加载事件、视图变化事件（position-changed, zoom-changed）、渲染事件（before-render）、交互事件（click, double-click, mouse-over）等。

---

## 导航栏组件

查看器支持自定义导航栏，可使用内置按钮或自定义按钮。

内置按钮包括：zoom-in、zoom-out、fullscreen、download、autorotate、stereo（需插件配合）等。

**文档：** https://photo-sphere-viewer.js.org/guide/navbar.html

---

## 回答工作流

1. **识别问题类型** —— 安装/配置/API/插件/事件/适配器
2. **路由资源** —— 根据问题类型选择对应的官方文档页面（见上方"问题路由"表）
3. **查阅验证** —— 打开对应文档页面，核实具体 API 签名、选项名称、返回值等细节，**不得仅凭记忆作答**
4. **给出答案** —— 附带精确的官方文档源链接（精确到具体类/方法/类型页面，而非仅首页）
5. **若仍不确定** —— 引导用户去官方文档：「最新信息请参见 [URL]」

---

## 相关链接

- **Guide / 配置：** https://photo-sphere-viewer.js.org/guide/config.html
- **Guide / 方法：** https://photo-sphere-viewer.js.org/guide/methods.html
- **Guide / 事件：** https://photo-sphere-viewer.js.org/guide/events.html
- **Guide / 导航栏：** https://photo-sphere-viewer.js.org/guide/navbar.html
- **Guide / 样式：** https://photo-sphere-viewer.js.org/guide/style.html
- **Guide / 适配器：** https://photo-sphere-viewer.js.org/guide/adapters/
- **Guide / 复用组件：** https://photo-sphere-viewer.js.org/guide/components/
- **Guide / 框架集成：** https://photo-sphere-viewer.js.org/guide/frameworks.html
- **迁移指南 (v4→v5)：** https://photo-sphere-viewer.js.org/guide/migration.html
- **更新日志：** https://photo-sphere-viewer.js.org/guide/changelog.html
- **开发与贡献：** https://photo-sphere-viewer.js.org/guide/development.html
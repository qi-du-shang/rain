# rain-bg

一个文件，给你的网页当雨景背景。Three.js + 云贴图全部内联，**零外链、零依赖**，`<script>` 引进来就铺满视口。

![桌面预览](preview-desktop.png)

## 快速使用

```html
<!-- 放在 <head> 或 body 末尾都行 -->
<script src="https://cdn.jsdelivr.net/gh/qi-du-shang/Rain@main/dist/rain-bg.js"></script>
```

就这样，页面背后开始下雨。内容照常写在 `<body>` 里，不用包任何容器、不用写定位样式。

只放一个文件也可以：把 `dist/rain-bg.js` 拷到仓库根目录，然后

```html
<script src="./rain-bg.js"></script>
```

GitHub Pages 上同样是纯静态文件，直接可以引：

```html
<script src="https://qi-du-shang.github.io/Rain/dist/rain-bg.js"></script>
```

## 调参数

全部走 `data-*`，写在同一个 `<script>` 标签上：

```html
<script src="rain-bg.js"
        data-rain="8000"        <!-- 雨点数量，默认手机 6000 / 桌面 15000 -->
        data-speed="0.8"        <!-- 雨速倍率，默认 1 -->
        data-opacity="0.9"      <!-- 整层透明度，默认 1，压暗当背景用 -->
        data-color="11111f"     <!-- 雾色 = 天空底色，默认 11111f -->
        data-z="-2"             <!-- 层级，默认 -1 -->
        data-dpr="1.5"          <!-- 像素比上限，默认手机 1.5 / 桌面 2 -->
        data-lightning="true"   <!-- 真正的闪电脉冲，默认关闭 -->
        data-texture="./cloud.png" <!-- 换掉内置云贴图 -->
        data-reduced-motion="false" <!-- 忽略系统「减少动态效果」，默认尊重 -->
        data-auto="false"       <!-- 不自动挂载，改成手动调 API -->
></script>
```

> `data-lightning` 默认是关的。原始 demo 写的是 `flash.power`，但 `PointLight.power` 在 r105 就已经被移除了，所以它其实从来没亮过——为了不改变原本的观感，这个真实脉冲做成了可选项。

## 手动控制

```html
<script src="rain-bg.js" data-auto="false"></script>
<script>
  var bg = RainBG.mount({ rainCount: 5000, speed: 1.2, opacity: 0.85 });
  // bg.el / bg.canvas / bg.renderer / bg.scene / bg.camera
  // bg.resize()  bg.start()  bg.stop()  bg.setSpeed(0.5)  bg.destroy()
</script>
```

ESM：

```js
import RainBG from './rain-bg.mjs';
const bg = RainBG.mount({ opacity: 0.9 });
bg.destroy();
```

`RainBG.create(opts)` 和 `mount` 等价，返回同一个实例对象；`destroy()` 会移除 DOM、释放几何体/贴图/渲染上下文，并把组件改动过的 `html/body` 背景样式还原。

## 它会自己处理这些

| 问题 | 处理方式 |
| --- | --- |
| 手机显示不全 | 组件自身铺满 `fixed` 容器，不依赖页面的 viewport / 高度写法 |
| 地址栏收放、转屏 | `resize` / `orientationchange` / `visualViewport` / `ResizeObserver` 四路监听，尺寸走 `dvh` 语义 |
| 竖屏两侧露空 | aspect < 1 时把垂直视场从 60° 补到最多 80° |
| 高 DPI 糊 | `setPixelRatio`，手机 1.5、桌面 2 封顶 |
| 手机掉帧 | 雨点手机 6000 / 桌面 15000；雨点每帧坐标从帧计数改成按真实时间缩放（120Hz 屏不会变两倍速） |
| 页面滚动、点击被挡 | 容器 `pointer-events:none`，永远不拦截交互 |
| 切到后台还在跑 | `visibilitychange` + `IntersectionObserver` 自动停帧 |
| 系统开了「减少动态效果」 | 降速到 0.35 倍并关掉闪电 |
| 没有 WebGL | 留一层同色底，不白屏，返回 `supported:false` |

**一个需要知道的点：** `position:fixed; z-index:-1` 的元素会被 `body` 的**纯色背景**盖住（浏览器先画负层级、再画 body 的背景）。所以组件挂载时会把 `body` 的纯色背景挪到 `html` 上，页面观感不变、雨景却能露出来。如果页面 `body` 用的是**渐变或图片背景**，组件不会去动它，这种情况请把背景改到 `html` 上，或者用 `data-z` 自己调层级。

## 结构

```
dist/rain-bg.js     构建产物，<script> 直接用（586 KB，three r105 + 云贴图都在里面）
dist/rain-bg.mjs    构建产物，ESM 版本
src/rain-bg.mjs     源码
build.js            构建脚本（node build.js）
demo.html           演示页
```

## 构建

```bash
npm run build     # 等价于 node build.js
```

需要本地存在 `../rain-responsive/smoke.png`（或改 `build.js` 里的 `SMOKE` 路径）和 `.build/three.min.js`（three r105 的压缩版）。

## 兼容性

Chrome / Edge / Safari / Firefox 近几年的版本，iOS 15+、Android Chrome 都是跑的 WebGL1 路径，不依赖 WebGL2。体积主要来自内联的 three.js；想再小就必须自己换掉 three 层。

## License

MIT

# 在 VitePress 页面嵌入 draw.io

VitePress 不自带 `DrawioViewer`。先看目标站点已注册的组件、支持的 props、相邻页面和资源目录，不要把其他项目的布局或组件当作默认。

例如，**仅当站点已支持 `DrawioViewer :data` 和 Vite 的 `?raw` 时**，可以这样嵌入可编辑源文件：

```vue
<ClientOnly>
  <DrawioViewer :data="flowXml" />
</ClientOnly>

<script setup>
import flowXml from './drawio/example-flow.drawio?raw'
</script>
```

路径、命名和脚本位置以站点约定为准。没有适配的 Viewer 时，保留源文件，依用户需要链接源图或展示已导出的预览，不擅自安装依赖或把项目内容上传到外部网站。

若只需缩小正文预览，先调整局部容器，不改共享 Viewer 或压缩源图。验证窄屏和宿主支持的放大交互。

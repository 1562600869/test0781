## 1. 架构设计

```mermaid
graph TD
    A["index.html - 单页面入口"] --> B["样式层 (CSS)"]
    A --> C["逻辑层 (JavaScript)"]
    C --> D["Canvas渲染模块"]
    C --> E["颜色混合算法"]
    C --> F["滑块控制模块"]
    C --> G["历史记录管理"]
    G --> H["localStorage 存储"]
```

## 2. 技术描述

- **前端技术栈**：纯原生 HTML5 + CSS3 + JavaScript (ES6+)
- **无外部依赖**：不使用任何框架或库，零配置即可运行
- **渲染技术**：Canvas 2D API 实现颜色混合可视化
- **数据持久化**：浏览器 localStorage 存储历史记录
- **部署方式**：静态单文件，直接打开 index.html 即可使用

## 3. 文件结构

| 文件 | 目的 |
|------|------|
| /index.html | 主页面，包含所有HTML结构 |

## 4. 核心数据结构

### 4.1 预设颜料数据

```javascript
const PAINT_COLORS = [
  { name: '钛白', hex: '#FAFAFA', rgb: [250, 250, 250] },
  { name: '柠檬黄', hex: '#FFF44F', rgb: [255, 244, 79] },
  { name: '镉黄', hex: '#FFCD00', rgb: [255, 205, 0] },
  { name: '镉红', hex: '#E30022', rgb: [227, 0, 34] },
  { name: '深红', hex: '#C21E56', rgb: [194, 30, 86] },
  { name: '群青', hex: '#2E5984', rgb: [46, 89, 132] },
  { name: '钴蓝', hex: '#0047AB', rgb: [0, 71, 171] },
  { name: '翠绿', hex: '#046307', rgb: [4, 99, 7] },
  { name: '生赭', hex: '#8A4B08', rgb: [138, 75, 8] },
  { name: '熟褐', hex: '#5C4033', rgb: [92, 64, 51] },
  { name: '象牙黑', hex: '#2C2C2C', rgb: [44, 44, 44] },
  { name: '朱红', hex: '#FF4500', rgb: [255, 69, 0] }
];
```

### 4.2 选中颜色状态

```javascript
interface SelectedColor {
  index: number;      // 颜料索引
  name: string;       // 颜料名称
  hex: string;        // HEX色值
  rgb: [number, number, number];  // RGB值
  ratio: number;      // 混合比例 0-100
}
```

### 4.3 历史记录结构

```javascript
interface HistoryItem {
  id: string;                    // 唯一标识
  timestamp: number;             // 时间戳
  colors: SelectedColor[];       // 选中的颜色及比例
  resultHex: string;             // 混合结果HEX
  resultRgb: [number, number, number];  // 混合结果RGB
}
```

## 5. 核心算法

### 5.1 RGB颜色混合算法

基于加权平均的颜料混合模拟：
```
R_total = Σ(Ri × ratioi) / Σ(ratioi)
G_total = Σ(Gi × ratioi) / Σ(ratioi)
B_total = Σ(Bi × ratioi) / Σ(ratioi)
```

### 5.2 互补色计算

```
互补色R = 255 - 原R
互补色G = 255 - 原G
互补色B = 255 - 原B
```

## 6. 关键模块说明

### 6.1 Canvas渲染模块
- 实时绘制选中颜色的渐变混合效果
- 使用 createRadialGradient 创建自然的颜料混合视觉

### 6.2 滑块控制模块
- 动态生成/销毁滑块组件
- 比例变更事件防抖处理

### 6.3 历史记录模块
- 最多保存10条记录
- 新记录插入队首，超出则删除队尾
- 支持点击记录快速恢复调色状态

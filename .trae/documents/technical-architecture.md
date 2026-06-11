## 1. 架构设计

```mermaid
graph TD
    subgraph "前端单页应用"
        A["UI 层：工具栏/面板/画布"]
        B["状态管理层：Automaton Engine"]
        C["渲染层：SVG Canvas Renderer"]
        D["模拟引擎：DFA/NFA Simulator"]
        E["存储层：LocalStorage + JSON 文件"]
    end

    A --> B
    A --> C
    B --> D
    C --> B
    D --> C
    B --> E
    E --> B
```

## 2. 技术说明

- **前端**：纯 HTML + CSS + 原生 JavaScript（ES6+），无框架依赖
- **图形渲染**：SVG（内嵌于 HTML），支持缩放与平移
- **状态管理**：基于发布-订阅模式的简易状态管理器
- **数据持久化**：JSON 文件导入/导出 + LocalStorage 自动保存
- **部署方式**：单个 HTML 文件，可直接在浏览器中打开

## 3. 核心模块设计

### 3.1 AutomatonEngine（自动机引擎）

```javascript
class AutomatonEngine {
    constructor()
    addState(x, y)              // 添加状态
    removeState(id)             // 删除状态及关联转移
    moveState(id, x, y)         // 移动状态
    setInitialState(id)         // 设置起始状态
    toggleAcceptState(id)       // 切换接受状态
    addTransition(fromId, toId, symbol) // 添加转移
    removeTransition(id)        // 删除转移
    updateTransitionSymbol(id, symbol)  // 更新转移字符
    setAlphabet(symbols)        // 设置字母表
    exportJSON()                // 导出为 JSON
    importJSON(json)            // 从 JSON 导入
    clear()                     // 清空
}
```

### 3.2 SimulatorEngine（模拟引擎）

```javascript
class SimulatorEngine {
    constructor(automaton)
    // DFA 模拟
    simulateDFA(input)          // 返回 SimulationResult[]
    // NFA 模拟
    simulateNFA(input)          // 返回 SimulationTree
    stepForward()               // 单步前进
    stepBackward()              // 单步后退
    reset()                     // 重置模拟
    getCurrentStates()          // 获取当前活跃状态
    epsilonClosure(states)      // 计算 ε-闭包（NFA）
}
```

### 3.3 CanvasRenderer（画布渲染器）

```javascript
class CanvasRenderer {
    constructor(svgElement, engine)
    render()                    // 全量渲染
    renderStates()              // 渲染状态节点
    renderTransitions()         // 渲染有向边
    renderGrid()                // 渲染背景网格
    highlightState(id)          // 高亮状态
    highlightTransition(id)     // 高亮转移
    clearHighlights()           // 清除所有高亮
    zoomIn/zoomOut()            // 缩放
    panTo(x, y)                 // 平移
}
```

### 3.4 InteractionHandler（交互处理器）

```javascript
class InteractionHandler {
    constructor(canvas, renderer, engine)
    handleMouseDown(event)      // 处理鼠标按下
    handleMouseMove(event)      // 处理鼠标移动
    handleMouseUp(event)        // 处理鼠标释放
    handleDblClick(event)       // 处理双击（创建状态/编辑边）
    handleWheel(event)          // 处理滚轮缩放
    handleKeyDown(event)        // 处理键盘（Delete 删除）
}
```

## 4. 预设示例定义

提供以下预设自动机：

1. **偶数二进制数检测器**：2 个状态，检测二进制数最低位是否为 0
2. **包含 "01" 子串检测器**：3 个状态，检测字符串是否包含子串 "01"
3. **结尾为 "00" 检测器**：3 个状态，检测二进制字符串是否以 "00" 结尾
4. **含偶数个 0 的检测器（NFA）**：展示非确定性转移
5. **a*b 模式匹配器**：检测任意数量 a 后跟一个 b

## 5. JSON 数据格式

```json
{
    "name": "偶数检测器",
    "alphabet": ["0", "1"],
    "states": [
        { "id": "s0", "x": 200, "y": 300, "isAccept": true },
        { "id": "s1", "x": 500, "y": 300, "isAccept": false }
    ],
    "transitions": [
        { "id": "t0", "from": "s0", "to": "s0", "symbol": "0" },
        { "id": "t1", "from": "s0", "to": "s1", "symbol": "1" },
        { "id": "t2", "from": "s1", "to": "s0", "symbol": "0" },
        { "id": "t3", "from": "s1", "to": "s1", "symbol": "1" }
    ],
    "initialState": "s0"
}
```
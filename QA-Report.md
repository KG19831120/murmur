# murmur MVP QA Report
**啄木鸟 QA Agent | 2026-03-25**
**测试路径：** `/Users/tal/Desktop/AI-Incubator/murmur-mvp/index.html`
**测试方式：** 代码审查 + 功能流程推演（静态分析）

---

## 📋 测试概要

| 维度 | 结果 |
|------|------|
| 功能完整性 | ⚠️ 部分通过 |
| 体验质量 | ⚠️ 需要修复 |
| AI 对话质量 | ❌ 不达标（非真 AI） |
| 边界情况处理 | ❌ 缺失 |
| 最终判定 | 🔧 **需要修复** |

---

## ✅ 优点（做得好的地方）

### 1. 视觉设计
- **iOS 风格还原度高**：Dynamic Island、状态栏、圆角卡片、渐变按钮，都非常接近 iOS 原生 App 的视觉语言
- **深色主题统一**：全 app 深色 (#0a0a0f)，视觉沉浸感好
- **渐变色点缀**：紫色渐变 (#667eea → #764ba2) 用得克制又好看
- **场景图标配色**：每个场景有独立的强调色（蓝/橙/红/粉/紫/绿），卡片层次分明

### 2. 动效细节
- **波形动画 (waveform)**：通话中的 7 根波浪条，延迟交错，视觉上模拟通话中的音频节奏，有临场感
- **打字指示器**：AI 响应前的三点加载动画，位置正确（气泡内），动画节奏舒适
- **消息滑入动画** (`slideUp`)：每条消息从下往上弹出，符合即时通讯的直觉预期
- **淡入动画** (`fadeIn`)：场景切换时整体轻微上浮，不生硬

### 3. 场景设计
- 6 个场景覆盖了真实的高频焦虑场景（面试/薪资/分手/相亲/提分手/催款），场景描述简洁有力
- 场景标签（icon + name + desc）的信息密度合适

### 4. 状态管理
- `currentScene` / `callStartTime` / `timerInterval` / `messageCount` / `callEnded` 等状态变量命名清晰，逻辑不混乱
- 所有 screen 切换统一走 `showScreen()`，没有遗漏

### 5. 通话计时器
- 通话时长实时显示 (MM:SS)，是实用的反馈信号

### 6. 反馈界面
- 分数圆圈 + 三段式反馈卡片（做得好的/提升空间/练习建议）逻辑完整
- 根据分数动态生成不同文案，有一定个性化

---

## 🐛 Bugs（按严重程度分类）

### 🔴 Critical（必须修复）

#### Bug #1：无法输入文字 —— 整个 App 的核心交互是 broken 的
**问题描述：**
- 输入区域 `.voice-hint` 点击后触发 `triggerInput()`，内部调用浏览器原生 `prompt()` 对话框
- 用户输入文字后，显示在 `.voice-hint` div 中（不可编辑）
- `.send-btn` 读取 `.voice-hint` 的 `textContent` 作为消息内容
- **致命问题**：
  1. 没有真正的文本输入框，`.voice-hint` 是 div，无法获得焦点、无法调出手机键盘
  2. 每次发消息都要等一个阻塞的 `prompt()` 弹窗，体验极差
  3. `prompt()` 是浏览器原生组件，和 iOS App 风格完全不搭
  4. Android/真机浏览器上行为不一致

**复现路径：**
1. 选择任意场景 → 点击"开始排练"
2. 进入通话界面
3. 点击"按住说话..."或"▲"按钮
4. 观察：弹出的是浏览器 prompt 而非 App 内置输入框

**修复建议：**
```javascript
// 替换 .voice-hint div 为真实的 textarea
// 修改 voiceHint 的 HTML 为：
<textarea class="voice-hint" id="voiceHint" placeholder="按住说话..." rows="1"></textarea>

// 修改 sendCustomMessage：
function sendCustomMessage(text) {
  addMessage('user', text);
  document.getElementById('voiceHint').value = ''; // 发送后清空
  // ... rest unchanged
}

// sendMessage 改为：
function sendMessage() {
  const hint = document.getElementById('voiceHint');
  const text = hint.value.trim();
  if (!text) return;
  sendCustomMessage(text);
}

// triggerInput 不再需要，删除
```

---

#### Bug #2：发送后输入框不清理，用户可重复发送同一内容
**问题描述：**
- `sendCustomMessage()` 执行后，`#voiceHint` 的内容从未被清空
- 用户发送"你好"后，`#voiceHint.textContent` 仍是"你好"
- 再次点击"▲"会重复发送"你好"
- 连点两次发送按钮会直接触发两条相同消息

**复现路径：**
1. 进入通话 → 点击"按住说话..." → 输入"你好" → 确认
2. 再次点击"▲"按钮
3. 观察：相同消息被发送了两次

**修复建议：**
在 `sendCustomMessage` 末尾添加：
```javascript
document.getElementById('voiceHint').value = '';
document.getElementById('voiceHint').textContent = '按住说话...';
```

---

#### Bug #3："按住说话"文案误导 —— 没有语音功能
**问题描述：**
- `.voice-hint` 的 placeholder 文案是"按住说话..."，暗示支持语音输入
- 但实际上完全没有语音功能，文字输入也依赖 prompt
- 文案和实际功能严重不符，是严重的用户预期管理失误

**修复建议：**
将文案改为 `"输入你想说的话..."` 或 `"输入回复..."`

---

### 🟡 Major（重要问题）

#### Bug #4：AI 对话完全不使用用户输入
**问题描述：**
- 用户在 Prepare 界面填写了两个 textarea：
  - `#goalInput`："你想练习说什么？"
  - `#targetInput`："你的目标"
- 但 `startCall()` 完全没有读取这两个字段
- AI 响应 `AI_RESPONSES` 是写死的静态数组，完全忽略用户内容
- 即使用户输入"我不想吐槽前任公司"，AI 仍然回复"很好，那你觉得自己的优势是什么？"

**这是对 MVP "AI 排练"概念的根本性违背。**

**修复建议：**
- MVP 阶段至少可以在 AI 回复前插入用户的练习目标作为系统提示
- 长期方案：接入真实 LLM API（GPT-4 / Claude），将用户输入作为 context 注入

---

#### Bug #5：对话轮次控制逻辑存在缺陷
**问题描述：**
- `messageCount` 只计算用户发送的消息，不包含 AI 的回复
- `if (messageCount >= 4) endCall()` → 用户发完第 4 条消息立即结束
- 此时 AI 的第 4 条回复还在 typing 动画中或刚出现，就被强制结束了
- 用户和 AI 的对话往往以 AI 最后一条回复结尾，但现在最后一条是用户的

**复现路径：**
1. 进入通话，发送 4 条消息
2. 第 4 条消息发出后立即跳转 Feedback 界面
3. 此时 AI 的最后一条回复可能还没显示完

**修复建议：**
```javascript
// 改为统计完整对话轮次（用户+AI为一轮）
let roundCount = 0;

function sendCustomMessage(text) {
  addMessage('user', text);
  showTyping();
  // ...
  setTimeout(() => {
    hideTyping();
    addMessage('ai', resp);
    roundCount++;
    if (roundCount >= 4) {
      setTimeout(endCall, 1500); // 等最后一条AI消息显示完再结束
    }
  }, ...);
}
```

---

#### Bug #6：反馈分数硬编码，无实际参考价值
**问题描述：**
- `showFeedback()` 中 `const score = 65 + Math.floor(Math.random() * 25);` 是完全随机的
- 和用户实际表现（说了什么、说得如何）完全无关
- 每次反馈都不一样，无法让用户感知"练习-进步"的闭环

**修复建议：**
- MVP 阶段至少基于：通话时长 + 对话轮次 + 场景类型 生成有逻辑的分数
- 长期接入 LLM 做真实对话质量评估

---

#### Bug #7：空输入没有拦截
**问题描述：**
- `startCall()` 只检查 `!currentScene`，不检查用户是否填写了练习内容
- `#goalInput` 和 `#targetInput` 都是选填，用户不填也能开始
- 导致 AI 和用户之间没有上下文，对话质量为零

**修复建议：**
```javascript
function startCall() {
  const goal = document.getElementById('goalInput').value.trim();
  const target = document.getElementById('targetInput').value.trim();
  if (!goal && !target) {
    alert('请至少填写一个练习目标，让 AI 更好地配合你练习');
    return;
  }
  // ...
}
```

---

### 🟢 Minor（次要问题）

#### Bug #8：Bottom Nav 导航样式存在但功能为空
- `.bottom-nav` 在 HTML 中存在，但每个 `<div class="nav-item">` 都没有 `onclick` 处理器
- 视觉上占据了 scene-screen 的底部空间，但没有实际作用
- **修复建议**：删除无功能的 nav，或在 MVP 阶段明确标注"更多场景开发中"

#### Bug #9：prepare 界面两个 textarea 标签文案和字段不匹配
- 标签文字："你想练习说什么？" → 对应 `#goalInput`
- 标签文字："你的目标" → 对应 `#targetInput`
- 这两个概念非常接近，容易让用户困惑该填什么
- **建议**：更明确地区分，例如：
  - "你想在这次通话中表达什么？"（开放式）
  - "你的通话目标是什么？"（具体目标）

#### Bug #10：状态栏时间硬编码为"21:48"
- 固定显示"21:48"，没有实时更新
- 影响真实感（虽然这是 MVP）

#### Bug #11：场景卡片激活状态没有视觉反馈
- `.scene-card:active` 有 scale + background 变化，但缺少 `border-color` 或 `box-shadow` 变化
- 选中场景后，进入 prepare 界面时没有高亮对应卡片

#### Bug #12：Scroll 区域 padding 不一致
- `.scene-grid` 有 `padding-bottom: 32px`
- 但 `prepare-body` 是 flex 布局，padding 在 `prepare-body` 本身上
- 两个 screen 的 scroll 区域 padding 风格不完全一致

---

## 🎨 体验问题

### UX #1：整个 App 没有真正的文本输入能力
- 这是最大的体验灾难。移动端用户期望点击输入框直接调出键盘
- `prompt()` 是桌面浏览器时代的交互模式，在移动端极度别扭

### UX #2：prepare 界面"开始排练"按钮的 enabled 状态
- 按钮没有任何 disabled 状态处理
- 用户完全不填内容也可以点击开始，没有任何感知反馈

### UX #3：通话中没有明确的"对方正在输入"提示
- AI 响应有 1.2~2 秒延迟，期间只有波形动画
- 波形的含义用户不一定理解，建议在旁边加文字："对方正在回复..."

### UX #4：结束通话的方式只有"✕"按钮
- 没有确认对话框，用户误点会直接跳到 feedback
- **建议**：点"✕"后弹出确认"确定要结束通话吗？"

### UX #5：输入框在键盘弹出后被遮挡
- 在 iOS Safari 上，键盘弹出可能遮挡消息列表底部
- 建议监听 `focus` 事件，动态调整 `.messages-container` 的 `padding-bottom`

### UX #6：场景选择后，没有返回时保持选择状态
- 从 prepare 界面点"←"返回，场景 grid 的选择状态被重置
- 用户需要重新选择场景

---

## 🤖 AI 对话质量测试

### 测试输入
- **场景**：求职面试
- **goalInput**："面试官问我为什么离职，我想要表达不想吐槽前任公司"
- **targetInput**："保持不卑不亢，不要抱怨，聚焦未来"

### AI 实际输出（随机）
> "很好，那你觉得自己的优势是什么？"

### 评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 相关性 | ❌ | 完全忽略用户输入的离职原因内容 |
| 场景匹配 | ⚠️ | 属于面试相关，但与用户具体问题无关 |
| 引导性 | ⚠️ | 能引导对话继续，但不是用户需要的 |
| 自然度 | ⚠️ | 语句通顺，但是 hardcoded 字符串 |
| 个性化 | ❌ | 所有用户收到相同的随机响应 |

**核心问题**：这不是 AI，是硬编码的预设回复池（`AI_RESPONSES` 对象）。完全没有理解能力，也没有生成能力。

**建议**：至少在 MVP 阶段，使用本地 LLM（如端侧模型）或免费 API（Claude/Hunyan 试用版）实现真正的对话生成。初期可以用 system prompt 注入用户目标。

---

## 📊 修复优先级

| 优先级 | 问题 | 工作量 |
|--------|------|--------|
| P0 | Bug #1：真实输入框 | 小 |
| P0 | Bug #2：发送后清空输入 | 小 |
| P0 | Bug #3：文案修正 | 微小 |
| P1 | Bug #7：空输入拦截 | 小 |
| P1 | Bug #5：对话轮次逻辑 | 中 |
| P1 | Bug #4：用户输入传递给对话 | 中（需架构调整） |
| P2 | Bug #6：反馈分数逻辑 | 小 |
| P2 | Bug #8：Nav 清理 | 微小 |
| P2 | UX #4：结束确认对话框 | 小 |
| P3 | 其他 Minor | - |

---

## 🏁 最终 Verdict

### 🔧 **需要修复（Must Fix Before Ship）**

**理由：**
1. **Critical Bug #1** 使 App 核心交互完全不可用 —— 无法输入文字
2. **Bug #4** 违背了产品核心价值主张 —— 不是真正的 AI 排练
3. **Bug #5** 通话结束逻辑有明显缺陷，影响用户体验闭环

**可以 Ship 的部分：**
- 视觉设计和动效质量已接近生产级别（P0 之外的亮点）
- 场景设计和信息架构清晰合理
- 反馈界面框架完整

**最短路径（Minimum Viable Fix）：**
1. 将 `prompt()` 替换为真实 textarea 输入框（1 小时）
2. 修复发送后清空逻辑（5 分钟）
3. 添加空输入拦截（10 分钟）
4. 修复对话轮次逻辑（20 分钟）
5. 将用户目标作为 system prompt 注入硬编码响应（1 小时）

完成以上 5 项后，产品可以达到 **"可展示的 MVP"** 标准。

---

*报告生成：啄木鸟 QA Agent | AI产品经纪公司*
*如有疑问，欢迎联系反馈迭代！*

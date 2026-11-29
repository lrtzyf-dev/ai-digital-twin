<div align="center">

# 数字分身 · AI Digital Twin

**用 Python 给手机做一个会聊天、有记忆、能互动的数字分身**

![License](https://img.shields.io/badge/License-MIT-0e9aa0)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB)
![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20HarmonyOS-3DDC84)
![LLM](https://img.shields.io/badge/LLM-OpenAI%20Compatible-7C5CFC)

</div>

![数字分身封面](docs/images/hero.png)

---

## 目录

- [项目简介](#项目简介)
- [功能特性](#功能特性)
- [效果演示](#效果演示)
- [系统架构](#系统架构)
- [核心实现](#核心实现)
- [快速开始](#快速开始)
- [项目结构](#项目结构)
- [路线图](#路线图)
- [免责声明](#免责声明)
- [联系方式](#联系方式)
- [License](#license)

---

## 项目简介

「数字分身」是一个运行在电脑上、通过数据线控制手机的个人 AI 助手。它接入 OpenAI 兼容的大模型，能够替我处理社交软件中的消息：用我的语气说话、记住每个聊过的人、自己逛广场、回复评论和 @。

它**不破解、不调用平台私有接口、不碰平台服务器**，所有动作都通过控件树模拟真人的点击、滑动和输入完成。

> 本仓库当前只公开**设计文档、架构图与核心实现思路**，完整可运行代码暂未开源。如需交流或获取完整程序，见文末[联系方式](#联系方式)。

---

## 功能特性

- 🤖 **两种工作模式**：草稿模式只写好等我确认；自动模式自己回复，首条亮明 AI 身份，带随机延迟和频率上限。
- 🧠 **长期记忆**：自动整理「摘要 + 关键事实」，支持手写备注，下次见面就知道对方是谁、聊过什么。
- 🔊 **语音转文字**：长按语音点「转文字」，结果补进记忆；转不出的不硬猜，留给本人处理。
- 🛍️ **广场互动**：扫描一屏动态，同时起草评论和私聊开场白，自动翻屏，连续 5 屏无新内容即停。
- 💬 **评论 / @ 回复**：读出通知、去重入库，把评论区的对话延续下去。
- 🛡️ **安全边界**：停止词暂停、每小时频率上限、防重复发送、数据全部留在本地。

---

## 效果演示

电脑端三栏控制台，读取本地真实数据库（当时 117 位联系人、4 条评论草稿）：

![控制台全貌](docs/images/console.png)

联系人详情里是完整聊天记录、AI 摘要、关键事实和手写备注：

![联系人详情](docs/images/console-detail.png)

广场助手处理真实动态，包含评论 / 私信草稿和运行日志：

![广场助手](docs/images/console-square.png)

左栏可调整工作模式与各项安全参数，密钥全程打码：

![左栏设置](docs/images/console-left.png)

---

## 系统架构

按数据流方向拆成六层，层与层之间只通过明确接口通信。换平台时只需重写最上层的页面识别，大脑和记忆完全复用：

![六层架构](docs/images/arch.png)

| 层级 | 职责 | 关键模块 |
| --- | --- | --- |
| 表现层 | 三栏网页控制台，每 2 秒轮询状态 | `web/index.html` |
| 服务层 | Flask REST API，仅监听 `127.0.0.1` | `app.py` |
| 编排层 | 单 worker 串行、动作队列、状态机 | `agent.py` |
| 能力层 | 大模型、记忆、三类页面操作 | `llm.py` / `memory.py` / `*_ui.py` |
| 设备层 | 安卓 / 鸿蒙统一抽象 | `device.py` |
| 物理层 | 手机 App，控件树快照 + 选择器定位 | — |

广场与评论两条链路的闭环：

![广场与评论闭环](docs/images/squareloop.png)

---

## 核心实现

### 1. 单 Worker + 动作队列

整个分身只有一个后台 worker，网页操作先入队、由 worker 串行执行，避免「两个念头同时伸手」：

```python
def _tick(self):
    # 网页动作优先，排队串行执行
    try:
        action = self.actions.get_nowait()
    except queue.Empty:
        action = None
    if action:
        kind, payload = action
        if kind == "send_draft":
            self._send_draft(*payload)
        elif kind.startswith("square_"):
            self._square_task(kind, payload)
        return
    # 没有待处理动作，才去扫描未读
```

### 2. 设备层适配安卓 / 鸿蒙

安卓（含鸿蒙 4.x）走 `ADB + uiautomator2`，纯血鸿蒙走 `hdc + hmdriver2`，连接时自动识别，上层无感知：

```python
def connect(platform="auto", serial="", hdc_dir=""):
    if platform in ("", "auto"):
        platform, serials = detect_platform(hdc_dir)
        if not platform:
            raise RuntimeError("没有检测到手机：检查数据线和 USB 调试授权")
    if platform == "harmony":
        return HarmonyDevice(serial, hdc_dir)
    return AndroidDevice(serial)
```

### 3. 选择器配置化，不写死坐标

控件通过选择器定位并写在配置里，App 更新导致 ID 变化时改配置即可，不用动代码：

```python
def matches(self, selector):
    if selector.startswith("type:"):
        return self.cls == selector[5:]
    if selector.startswith("texthas:"):
        return selector[8:] in self.text
    if selector.startswith("ridhas:"):
        return selector[7:].lower() in self.rid.lower()
    return bool(selector) and self.rid == selector
```

### 4. 最长重叠后缀，只追加新消息

屏幕内容是完整聊天的一个窗口，开头和数据库末尾重叠。用最长重叠后缀对齐，保证不重复入库：

```python
overlap = 0
for k in range(min(len(stored), len(visible)), 0, -1):
    if stored[-k:] == visible[:k]:
        overlap = k
        break
new = visible[overlap:]   # 只插入真正新的部分
```

### 5. 发送回读确认，不重复点击

点击发送不代表成功，重新读屏确认目标消息出现才算；确认不了就停手，绝不重复点：

```python
before = count_my_message(target)
# ... 写入、点发送 ...
while time.time() < deadline:
    if count_my_message(target) > before:
        return True
return False
```

### 6. 停止词硬暂停

对方消息命中停止词（别烦我、拉黑等），立刻标记暂停，不再回复：

```python
hit = next((w for w in stop_words if w in joined), None)
if hit:
    memory.update_contact(name, paused=1, pause_reason=f"对方说了“{hit}”")
```

---

## 快速开始

```bash
# 1. 环境依赖（Python 3.10+）
pip install flask requests
pip install uiautomator2   # 安卓 / 鸿蒙 4.x
pip install hmdriver2      # 纯血鸿蒙 NEXT

# 2. 手机开启「USB 调试」，用数据线连接电脑

# 3. 在 config.json 填写模型接口、密钥与控件选择器

# 4. 启动控制台
python app.py
# 浏览器自动打开 http://127.0.0.1:8765
```

> 完整可运行程序当前未随仓库公开，需要可通过[联系方式](#联系方式)获取。

---

## 项目结构

```
ai-digital-twin/
├── app.py                  # Flask 控制台入口
├── soul_ai/
│   ├── agent.py            # 编排层：单 worker + 动作队列
│   ├── device.py           # 设备层：安卓 / 鸿蒙适配
│   ├── memory.py           # 记忆：重叠后缀 + 摘要事实
│   ├── llm.py              # 大模型：OpenAI 兼容 + 提示词
│   ├── soul_ui.py          # 聊天页操作
│   ├── square_ui.py        # 广场操作
│   └── comment_ui.py       # 评论 / @ 操作
├── web/index.html          # 三栏网页控制台
├── data/                   # SQLite 本地数据（不入库）
└── docs/images/            # 文档图片（本仓库）
```

---

## 路线图

- [x] 自动 / 草稿双模式、长期记忆、语音转文字
- [x] 广场互动、评论 / @ 回复、安全边界
- [ ] 多平台页面适配（抽象出通用页面识别层）
- [ ] 记忆检索增强（RAG）与可视化
- [ ] 完整代码开源与使用文档

---

## 免责声明

本项目仅用于**技术学习与研究**，不针对任何具体平台，不破解、不调用私有接口、不抓取服务端数据。使用时请遵守各平台规则与当地法律法规，理性、克制地使用自动化，由此产生的一切后果由使用者自行承担。

---

## 联系方式

如果对项目感兴趣，或想交流大模型 / Agent / 设备自动化，欢迎加我微信：

<div align="center">

<img src="docs/images/wechat-qr.jpg" alt="微信二维码" width="260"/>

</div>

添加时请**简单备注来意**，例如：

- `数字分身-GitHub`：想了解或获取完整程序；
- `Agent 交流`：想交流大模型、Agent 或 RAG；
- `设备自动化`：想交流安卓 / 鸿蒙控件自动化。

平时消息较多，**未备注的好友申请可能无法及时通过**，还请理解 🙏

---

## License

基于 [MIT License](LICENSE) 开源。

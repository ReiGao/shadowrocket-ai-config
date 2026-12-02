# Shadowrocket 极简 AI 独立分流配置指南

本目录包含一份为 **Shadowrocket（小火箭）** 定制的极简分流配置文件 `ai-minimal.conf`，无去广告、无 MITM、无多余策略组。

## 分流逻辑一览

| 流量类型 | 命中策略 | 实际出口 |
| :--- | :--- | :--- |
| 局域网 / 内网 IP | `DIRECT` | 本地直连 |
| 国内 AI（DeepSeek、Kimi、豆包、通义千问、智谱等） | `DIRECT` | 本地直连 |
| 海外 AI（ChatGPT、Claude、Gemini、Grok、Perplexity、Cursor、Copilot、Windsurf、Midjourney、Suno 等）+ Apple Intelligence | `AI` | 你在 `AI` 策略组里指定的专属节点 |
| 中国大陆网站与 IP | `DIRECT` | 本地直连 |
| 其余所有海外流量（普通 Google、YouTube、GitHub、社交媒体等） | `PROXY` | 你在小火箭**首页**选中的日常节点 |

---

## 导入与启用步骤（iPhone / iPad / Mac）

### 1. 将配置导入 Shadowrocket
任选其一即可：
- **直接从 GitHub 远程 URL 导入（推荐，后续可一键更新）**：
  1. 复制下方 Raw 链接：
     ```text
     https://raw.githubusercontent.com/ReiGao/shadowrocket-ai-config/main/ai-minimal.conf
     ```
  2. 打开 Shadowrocket → 底部 **配置** → 点击右上角 **`+`** → 粘贴链接并点击 **下载**。
- **AirDrop**：在 Mac 上右键 `ai-minimal.conf` → **共享 → 隔空投送** 到 iPhone，选择用 **Shadowrocket** 打开，点击导入。
- **本地直接编辑**：在 Shadowrocket → **配置** → 点击已有本地配置 → **编辑纯文本**，粘贴 `ai-minimal.conf` 全部内容并保存。

### 2. 启用配置并设置全局路由
1. 在 Shadowrocket 底部进入 **配置** 页面，点击 `ai-minimal.conf`，选择 **使用配置**（确保右侧出现蓝色勾选 `✓`）。
2. 回到 **首页**，将 **全局路由** 切换为 **配置**（如果选成「代理」或「直连」，分流规则不会生效）。

### 3. 分别指定两个节点
1. **指定 AI 专属节点**：
   - 在首页下方的代理分组中（或在 **配置 → `ai-minimal.conf` → 代理分组** 中）点开 **`AI`** 策略组。
   - 点选一个支持 AI 服务且 IP 干净的节点（例如美国/日本/新加坡稳定节点）。
   - 如果某天不想分流，直接在 `AI` 组里点选 `PROXY` 即可临时跟随首页节点。
2. **选择日常节点**：
   - 像平时一样，直接在 **首页节点列表** 中勾选另一个节点即可。所有非 AI 的海外流量会自动走这个节点。

---

## 如何快速验证分流是否生效

打开 Shadowrocket → **配置** → 点击 `ai-minimal.conf` → **规则测试**（或 **设置 → 诊断 → 规则测试**），依次输入以下域名测试：

- 输入 `chatgpt.com` / `claude.ai` / `gemini.google.com` / `cursor.com` / `apple-relay.apple.com` → 应返回 **`AI`**
- 输入 `deepseek.com` / `baidu.com` / `taobao.com` → 应返回 **`DIRECT`**
- 输入 `google.com` / `youtube.com` / `github.com` → 应返回 **`PROXY`**

---

## 日常如何手动补充新 AI 域名

如果以后遇到新出的海外 AI 网站想走 AI 节点，只需在 Shadowrocket 里点击 `ai-minimal.conf` → **编辑纯文本**，在 `# ==================== 3. 海外 AI 本地精确规则 ====================` 下方加一行即可：

```ini
DOMAIN-SUFFIX,新网站主域名.com,AI
```

想让某个国内新网站强制直连，则在 `# ==================== 2. 国内 AI 优先直连 ====================` 下方加一行：

```ini
DOMAIN-SUFFIX,新国内域名.com,DIRECT
```

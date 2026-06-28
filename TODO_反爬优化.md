# TODO — 反爬虫场景优化

> 创建时间：2026-06-28  
> 背景：OpenManus 访问携程机票搜索时被 whaleguard 反爬机制拦截，表单元素定位不准确，任务执行失败。

---

## 1. 反爬场景 RAG 知识库

### 目标
将反爬网站的访问经验沉淀为可复用的 RAG 知识库，Agent 遇到同类网站时自动检索匹配的应对策略。

### 待办子项

- [ ] **1.1 设计 RAG 数据结构**
  - 每条记录包含：网站域名、反爬类型（验证码/IP封禁/JS挑战/动态渲染/请求头校验...）、特征指纹、成功访问策略、失败记录
  - 示例结构：
    ```json
    {
      "domain": "ctrip.com",
      "anti_crawl_type": ["whaleguard", "url_redirect", "dynamic_form"],
      "indicators": ["page text: 'whaleguard block'", "302 to international channel"],
      "strategies": [
        {
          "action": "use_domestic_channel_url",
          "url": "/online/channel/domestic",
          "success_rate": "high"
        }
      ],
      "last_updated": "2026-06-28"
    }
    ```

- [ ] **1.2 实现 RAG 存储层**
  - 选定向量数据库（ChromaDB / FAISS / LanceDB）
  - 存储位置：`app/rag/anti_crawl_store/`
  - 支持增量追加和去重

- [ ] **1.3 实现检索 & 注入流程**
  - Agent 执行 `go_to_url` 前先查询 RAG → 有匹配策略则注入 system prompt
  - `extract_content` 触发反爬关键词（如 "whaleguard"）时自动记录并告警
  - 任务结束后收集成功/失败数据 → 写入 RAG

- [ ] **1.4 建立 Skill 机制**
  - 每个反爬场景封装为独立 Skill（如 `skill_ctrip_flight_search`）
  - Skill 包含：前置条件 → 操作序列 → 预期结果 → 异常处理
  - Agent 可从 RAG 检索到 Skill 并直接执行

- [ ] **1.5 持续优化闭环**
  - 定义反馈接口：Agent 执行后报告成功/失败 → 自动更新策略权重
  - 定期人工 Review 高频失败场景，手动补充策略

### 参考优先级

| 网站 | 反爬类型 | 优先级 |
|------|---------|--------|
| 携程 (ctrip.com) | whaleguard + 动态表单 + URL 重定向 | 🔴 高 |
| 其他待补充... | — | 🟡 后续 |

---

## 2. GUI 视觉定位能力

### 目标
通过页面截图 + 视觉模型定位元素精确坐标，替代不可靠的 index 点击方式。

### 待办子项

- [ ] **2.1 截图工具集成**
  - 为 browser_use 工具添加 `screenshot` action
  - 返回当前页面的完整截图（Base64 或文件路径）
  - 支持全页截图 + 可视区域截图

- [ ] **2.2 视觉模型定位（VLM-based Element Locator）**
  - 输入：截图 + 目标描述（如 "点击出发城市输入框"）
  - 视觉模型（如 GPT-4V / Claude Vision / 本地模型）返回元素坐标 `(x, y)`
  - 将坐标转换为 Playwright 的精确点击事件

- [ ] **2.3 toolcall 流程改造**
  ```
  旧流程：click_element(index=1)   → 经常点错
  新流程：screenshot → VLM定位(x,y) → click_at(x,y) → 精准点击
  ```

- [ ] **2.4 元素参考截图库**
  - 对每个 Target URL 维护参考截图 + 已标注元素坐标
  - Agent 可用当前截图与参考截图对比 → 确认元素位置是否正确
  - 相似度匹配（SSIM / pixel diff）

- [ ] **2.5 视觉定位缓存**
  - 同页面同元素的位置缓存（页面结构不变时无需重复调用 VLM）
  - 缓存失效条件：页面截图发生显著变化

---

## 实施优先级

```
Phase 1（短期）：screenshot + VLM 定位 → 解决携程表单填写问题
Phase 2（中期）：RAG 知识库搭建 → 沉淀经验、跨场景复用
Phase 3（长期）：Skill 机制 + 自动闭环优化
```

---

## 备注 / 讨论

- 携程 whaleguard 反爬可能还需要额外处理 User-Agent、Cookie、TLS 指纹等，单纯的 RAG+GUI 不一定完全解决，可能需要配合反反爬插件
- VLM 方案的成本（API 调用费用）需要评估，可考虑先用轻量模型做粗定位，再用大模型精定位
- 截图方案要考虑页面懒加载、无限滚动等场景

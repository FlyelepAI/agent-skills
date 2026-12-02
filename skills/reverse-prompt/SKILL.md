---
name: reverse-prompt
description: >-
  通过 Flyelep 反推提示词 API，从参考图片或视频反推出可直接用于 AI 生图、生视频的提示词，可选把结果里的产品换成用户自己的产品。
  当用户要求反推提示词、拆解爆款视频或图片的提示词、根据参考素材写生成提示词时使用此技能。
---
# Flyelep 反推提示词
通过 Flyelep AI Tool API 反推参考素材（图片 / 视频，1~3 个）的提示词，结果按段落整理（角色与造型、风格与场景、声音、时间线），可直接粘贴到 AI 生图、生视频工具。传了产品图时，结果里的主体/产品会换成用户的产品，改写处用 `⟦` `⟧` 包住。

**重要：这是一个 HTTP API 调用技能。必须通过 HTTP POST 请求调用 API 接口，禁止通过浏览器访问 Flyelep 网站。**
**注意：此接口为异步接口，只返回任务ID，需要通过 `queryTaskResult` 轮询获取反推结果。**

## API 接口信息

- **认证方式**: 在请求头中传入 `secretKey`（密钥需由用户在 Flyelep 开放平台申请：https://www.flyelep.cn/controlboard）
- **Content-Type**: `application/json`

请求头示例：

```http
Content-Type: application/json
secretKey: 用户提供的API密钥
```

> **安全说明**：不要将真实密钥写入技能文件、示例代码仓库或持久化配置中，应在运行时由用户动态提供。

### 创建任务

- **URL**: `POST https://www.flyelep.cn/prod-api/poster-design/api/v1/aiTool/reversePrompt`
- **超时时间**: 建议 60 秒（接口立即返回任务ID）

### 查询结果

- **URL**: `POST https://www.flyelep.cn/prod-api/poster-design/api/v1/poster/queryTaskResult`
- **超时时间**: 建议 30 秒

## 请求 Body

创建任务（只反推）：
```json
{
  "sourceUrls": ["https://example.com/hot_video.mp4"],
  "description": "侧重运镜和节奏",
  "language": "中文简体"
}
```

创建任务（反推并换成自己的产品）：
```json
{
  "sourceUrls": ["https://example.com/hot_video.mp4"],
  "productImageUrls": ["https://example.com/my_product.png"]
}
```

查询结果：
```json
{
  "agentGenerateTaskId": "任务ID"
}
```

## 响应格式

创建任务（异步）：
```json
{
  "code": 200,
  "data": {
    "agentGenerateTaskId": "2072923591164715009"
  }
}
```

查询任务结果：
```json
{
  "code": 200,
  "data": {
    "status": 2,
    "consumePoints": 2,
    "taskList": [
      {
        "taskStatus": 2,
        "executeResult": "【角色与造型】\n女生：……拿着⟦墨绿色陶瓷随行杯⟧……\n【风格与场景】\n……\n【声音】\n……\n【时间线】\n0.0–1.5 秒：……"
      }
    ]
  }
}
```

- `code=200` 表示调用成功；业务失败（参数校验、算力不足等）时 HTTP 状态码仍是 200，`code` 非 200，原因在 `msg` 里
- `data.agentGenerateTaskId` 为异步任务ID（字符串，避免长整型精度丢失），原样用于后续查询
- `data.taskList[].taskStatus`: 0-待生成，1-生成中，2-成功，3-失败；每次只有 1 条，看 `taskList[0]` 即可
- `data.taskList[].executeResult`: 成功时为反推全文，失败时为失败原因
- `data.status`（整体状态，1 进行中 / 2 成功 / 3 失败）：**不为 1 即可停止轮询**
- `data.consumePoints`：本次实际消耗的算力

### 结果格式

- `【标题】` 独占一行为一个分段，标题随输出语言翻译；分段依次为角色与造型、风格与场景、声音、时间线
- 传了 `productImageUrls` 时，因替换而改写的文字用 `⟦` 和 `⟧` 包住；展示或复制给用户时去掉这两个符号即可
- 正文最多约 2000 字

## 参数说明

> **重要**：`sourceUrls` 必须向用户索取，agent 不可自行填写。调用前先向用户确认是否要换成自己的产品。

| 字段 | 必传 | 说明 |
|------|------|------|
| sourceUrls | 是 | 参考素材地址数组，图片或视频可混传，1~3 个；可传公网链接，服务端会先转存再反推 |
| productImageUrls | 否 | 产品图地址数组，最多 6 张；传了即把结果里的主体/产品换成产品图 |
| description | 否 | 反推要求，最多 500 字，如「侧重运镜」「保留字幕」 |
| language | 否 | 输出语言，如 `中文简体`、`英文`、`日语`，也接受 `zh` / `en` / `ja` / `ar` / `pt`；不传按中文简体；`description` 里写明语言时以描述为准 |

**素材说明**：
- 地址必须是 http/https 链接，且能公开访问；无法下载的链接任务会失败（不扣算力）
- 抖音、小红书、快手等分享链接不能直接传，先调用 `POST /prod-api/poster-design/api/v1/aiTool/parseShortVideo`（Body：`{"url": "分享链接或分享文案"}`，识别成功另扣一次算力）拿到 `data.videoUrl`，再填入 `sourceUrls`
- 用户提供本地文件时，先按「本地文件上传」章节换取公网直链

**计费**：反推成功按次扣 2 算力，失败（含素材下载失败）不扣；提交时余额不足直接报错，不建任务

## 异步任务流程

1. 调用 `reversePrompt` 提交任务，从响应 `data.agentGenerateTaskId` 获取任务ID
2. 用 `agentGenerateTaskId` 调用 `queryTaskResult` 轮询（视频素材通常 1~3 分钟，建议每 5 秒查一次）
3. `data.status=1` 时继续轮询
4. `taskStatus=2` 时 `executeResult` 为反推全文，按分段展示给用户
5. `taskStatus=3` 时 `executeResult` 为失败原因，停止轮询

> **轮询策略**：整体超时建议设置为 15 分钟

## 本地文件上传

用户提供的是本地文件路径而不是公网直链时，先上传换取直链。已安装 `file-upload` 技能时以该技能为准；未安装时按下面的说明直接调用上传接口。

- **URL**: `POST https://www.flyelep.cn/prod-api/poster-design/api/v1/file/upload`
- **请求方式**: `multipart/form-data`，文件字段名固定为 `file`，单次只能上传一个文件，多个文件并发调用多次
- **认证方式**: 请求头传 `secretKey`，与本技能使用同一个密钥
- **超时时间**: 视频体积大、上传耗时长，建议 300 秒
- **不要手动设置 `Content-Type` 请求头**，让 HTTP 客户端自动生成带 boundary 的值
- **文件名必须带正确后缀**，服务端靠后缀判断格式
- 上传不消耗算力；成功响应取 `data.fullPath` 作为公网直链，**只保证 24 小时内可访问**
- 网络慢（如在海外）或上传经常超时，可改用直传：先取凭证，再把文件直接传到对象存储，最后登记换取 `fullPath`，做法见 `file-upload` 技能「直传」一节

```bash
# Windows/PowerShell
curl.exe -X POST "https://www.flyelep.cn/prod-api/poster-design/api/v1/file/upload" -H "secretKey: 你的密钥" --max-time 300 -F "file=@C:/path/to/reference.mp4"

# macOS/Linux
curl -X POST "https://www.flyelep.cn/prod-api/poster-design/api/v1/file/upload" -H "secretKey: 你的密钥" --max-time 300 -F "file=@./reference.mp4"
```

## 调用示例

> **跨平台调用说明**：
> - 请求头必须包含 `Content-Type: application/json; charset=utf-8` 和 `secretKey`
> - **Windows/PowerShell**：因 GBK 编码问题，必须先将 JSON 写入临时文件 `payload_temp.json`（UTF-8 无 BOM），再用 `curl.exe --% --data-binary @payload_temp.json` 发送请求。使用 Write 工具创建文件，或用 .NET API `[System.IO.File]::WriteAllText("payload_temp.json", $json, [System.Text.UTF8Encoding]::new($false))`。调用后用 `rm payload_temp.json` 清理。
> - **macOS/Linux**：bash/zsh 默认 UTF-8，可直接内联 JSON

### 示例：反推爆款视频并换成自己的产品

**Windows/PowerShell**：

步骤 1：创建 `payload_temp.json`：
```powershell
[System.IO.File]::WriteAllText("payload_temp.json", '{"sourceUrls":["https://example.com/hot_video.mp4"],"productImageUrls":["https://example.com/my_product.png"],"language":"中文简体"}', [System.Text.UTF8Encoding]::new($false))
```

步骤 2：提交任务：
```bash
curl.exe --% -X POST "https://www.flyelep.cn/prod-api/poster-design/api/v1/aiTool/reversePrompt" -H "Content-Type: application/json; charset=utf-8" -H "secretKey: 你的密钥" --max-time 60 --data-binary @payload_temp.json
```

步骤 3：用返回的任务ID写查询请求并轮询（每 5 秒左右，直到 `data.status` 不为 1）：
```powershell
[System.IO.File]::WriteAllText("payload_temp.json", '{"agentGenerateTaskId":"2072923591164715009"}', [System.Text.UTF8Encoding]::new($false))
```
```bash
curl.exe --% -X POST "https://www.flyelep.cn/prod-api/poster-design/api/v1/poster/queryTaskResult" -H "Content-Type: application/json; charset=utf-8" -H "secretKey: 你的密钥" --max-time 30 --data-binary @payload_temp.json
```

步骤 4：清理临时文件：
```bash
rm payload_temp.json
```

**macOS/Linux**：

提交任务：
```bash
curl -X POST "https://www.flyelep.cn/prod-api/poster-design/api/v1/aiTool/reversePrompt" -H "Content-Type: application/json; charset=utf-8" -H "secretKey: 你的密钥" --max-time 60 --data-binary '{"sourceUrls":["https://example.com/hot_video.mp4"],"productImageUrls":["https://example.com/my_product.png"],"language":"中文简体"}'
```

查询结果（每 5 秒左右轮询，直到 `data.status` 不为 1）：
```bash
curl -X POST "https://www.flyelep.cn/prod-api/poster-design/api/v1/poster/queryTaskResult" -H "Content-Type: application/json; charset=utf-8" -H "secretKey: 你的密钥" --max-time 30 --data-binary '{"agentGenerateTaskId":"2072923591164715009"}'
```

## 常见错误及解决方案

| 错误 | 原因与解决 |
|------|-----------|
| HTTP 401 / `code` 非 200 | `secretKey` 无效、缺失或已过期，确认请求头是否正确传入 |
| `请先上传反推素材` | `sourceUrls` 必传，至少 1 个 |
| `反推素材最多3个` | `sourceUrls` 不超过 3 个 |
| `产品素材最多6张图片` | `productImageUrls` 不超过 6 张 |
| `反推描述最多500字` | 缩短 `description` |
| 图片地址不合法 | 地址必须是 http/https 链接，一个数组元素只放一个地址 |
| 算力不足 | 充值后重试；提交时余额不足不会建任务 |
| `taskStatus=3`，`素材下载失败，请确认链接可公开访问` | 链接无法公开下载，换成直链或先用「本地文件上传」换取直链 |
| `taskStatus=3`，`反推失败，请换一个素材或稍后重试` | 素材无法识别或模型繁忙，换素材或稍后重试；失败不扣算力 |

## 执行流程

1. **向用户询问 `secretKey`**（API 密钥必须由用户提供，agent 不可自行填写）
2. 收集参考素材 URL（分享链接先解析成视频地址，本地文件先上传）
3. 询问是否要换成自己的产品，要的话收集产品图 URL
4. 按需填写 `description`、`language`，调用创建任务接口，获取 `data.agentGenerateTaskId`
5. 轮询 `queryTaskResult`，成功后按 `【标题】` 分段展示反推结果，去掉 `⟦` `⟧` 或在展示时标出替换处
6. 用户需要时，可把结果作为 `generate-video`、`gen-hot-video`、`async-free-creation` 等技能的提示词继续生成

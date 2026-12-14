---
title: 文件管理
description: 在 Langflow 里集中上传与管理 Flow 用到的资源，含上传上限、运行时加载与存储后端。
sidebar:
  order: 7
---

Langflow 服务器提供一个集中存放 Flow 所用资源的地方，存好之后可在所有 Flow 间复用。

## 入口与操作

- **桌面版**：在 Projects 页打开 My Files。
- **OSS**：使用服务器的 `/files` 端点。
- **API**：文件端点支持程序化操作。

在界面里可一次添加多个资源，再重命名、复制、下载或删除。批量下载会以 zip 返回。

## 上限与在 Flow 里使用

- 默认上传上限 **1024 MB**，可用环境变量 `LANGFLOW_MAX_FILE_SIZE_UPLOAD` 覆盖。
- Read File 等组件可选择已存资源，但只列出该组件接受的类型；其它格式需换组件或先转换。
- 运行时加载需要把文件路径参数暴露为 tweak，上传资源后在请求里传入返回的 path，可传多个。

## 媒体与存储

- **图片**：PNG、JPG/JPEG、GIF、BMP、WebP 可通过 Playground 或 run API 以 base64 发送。
- **视频**：见 **Twelve Labs** 与 **YouTube** bundle。
- **存储**：默认本地，也支持 AWS S3。Google Drive 处理仅通过某些组件提供，且不支持环境变量配置。

## 配置文件存储

本地存储是默认后端，文件存在 Langflow 配置目录；要改用 S3，在 `.env` 中设置：

```text
LANGFLOW_STORAGE_TYPE=s3
LANGFLOW_OBJECT_STORAGE_BUCKET_NAME=S3_BUCKET_NAME
LANGFLOW_OBJECT_STORAGE_PREFIX=S3_BUCKET_DIRECTORY
AWS_ACCESS_KEY_ID=S3_ACCESS_KEY
AWS_SECRET_ACCESS_KEY=S3_ACCESS_SECRET_KEY
AWS_DEFAULT_REGION=S3_REGION
```

AWS 凭据需要有读写、删除和列举对象等权限。相关环境变量：

| 变量 | 格式 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `LANGFLOW_STORAGE_TYPE` | 字符串 | `local` | 存储后端，可选 `local` 或 `s3`。 |
| `LANGFLOW_OBJECT_STORAGE_BUCKET_NAME` | 字符串 | 未设置 | S3 桶名，`s3` 时必填。 |
| `LANGFLOW_OBJECT_STORAGE_PREFIX` | 字符串 | 未设置 | 桶内的可选前缀目录。 |
| `LANGFLOW_OBJECT_STORAGE_TAGS` | JSON 对象 | 未设置 | 给 S3 对象附加的标签，例如 `{"env": "prod"}`。 |

切换到 S3 不会自动搬走已有文件。要迁移，先停止 Langflow，再用切换前的本地配置运行：

```bash
LANGFLOW_STORAGE_TYPE=local langflow relocate-files --bucket S3_BUCKET_NAME --prefix S3_BUCKET_DIRECTORY
```

该命令会检查桶和凭据，按原键复制文件，并把聊天记录里的本地路径改写为 S3 后端可读的形式。可以加 `--dry-run` 预览，`--username` 只迁移某个用户，`--json` 供程序读取进度。不删除本地文件，已存在的相同对象会跳过，中断后可重跑。

## 另见

- [构建 Flows](/docs/concepts/flows/)
- [发布与集成](/docs/concepts/publish/)

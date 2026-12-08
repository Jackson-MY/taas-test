# TaaS LAVA Guide

本仓库通过 [`.github/workflows/taas_lava.yml`](.github/workflows/taas_lava.yml) 在 GitHub Actions 中提交并监控 TaaS LAVA Job。

## 触发方式

Workflow 支持手动运行（`workflow_dispatch`），并监听以下 Pull Request 事件：

- `opened`：创建 PR
- `reopened`：重新打开 PR
- `synchronize`：向 PR 推送新 commit
- `closed`：关闭 PR；如果 PR 未合并，则查找并终止该 PR 尚未结束的 TaaS Job

同一个 PR 只保留最新一次 GitHub Actions 运行。新 commit 会取消旧的 workflow run，但已经提交到 TaaS 的 Job 需要通过 PR 关闭流程终止。

## GitHub Secret

运行前需要在仓库的 Actions secrets 中配置：

```text
QCOM_QDC_API_KEY
```

该 Secret 用于访问以下 TaaS API：

```text
https://tst.api.qualcomm.com/devicecloud/v2/taas
```

## 配置文件

当前 workflow 使用的入口配置是：

[`Build_Board_config/taas_build_board-config_lava.json`](Build_Board_config/taas_build_board-config_lava.json)

它是一个 JSON 数组，每个元素代表一个独立的 TaaS Job。目前包含：

| TaaS Board | LAVA Job 定义 |
| --- | --- |
| `CQ2390M` | [`job_shikra-TDC0000359L8.yaml`](Build_Board_config/JobYamls/job_shikra-TDC0000359L8.yaml) |
| `QCS8275` | [`job_QCS8275.yaml`](Build_Board_config/JobYamls/job_QCS8275.yaml) |

`Build_Board_config/JobYamls/` 用于保存完整的 LAVA Job 定义，包括设备类型、构建产物、刷机、启动、登录、测试项目和超时设置。

[`Build_Board_config/taas_build_board-config.json`](Build_Board_config/taas_build_board-config.json) 是另一份独立配置，当前没有被 `taas_lava.yml` 引用，因此 PR 触发时不会读取或提交它。

## POST 请求体如何生成

Workflow 不会将 JSON 或 YAML 文件作为附件上传。提交前会执行以下转换：

1. 读取 `taas_build_board-config_lava.json` 中的每个数组元素。
2. 读取该元素 `testPlan.contentFile` 指向的 YAML 文件。
3. 删除 `contentFile`，将 YAML 的完整文本写入 `testPlan.content`。
4. 添加当前仓库、commit、PR 和分支信息。
5. 每个数组元素分别发送一次 `POST /jobs` 请求。

请求体结构示例：

```json
{
  "board": "QCS8275",
  "testPlan": {
    "content": "job_QCS8275.yaml 的完整文本"
  },
  "callback": {
    "owner": "repository-owner",
    "repo": "repository-name",
    "sha": "pull-request-head-sha",
    "prNumber": 123
  },
  "metadata": {
    "branch": "pull-request-branch",
    "triggeredBy": "github-actions"
  }
}
```

提交地址：

```text
POST https://tst.api.qualcomm.com/devicecloud/v2/taas/jobs
```

两个配置元素会生成两个独立的 POST 请求，并行提交到 TaaS。

## 结果处理

提交成功后，workflow 每 30 秒查询一次 Job 状态，最长等待 2 小时。所有 Job 结束后，它会读取 Job 信息和测试结果，并写入 GitHub Actions Job Summary。

如果 workflow 失败，会在对应 PR 中添加失败评论。对于未合并而关闭的 PR，workflow 会按仓库、PR 编号和 head SHA 查找仍在运行的 Job，并调用终止接口。

## 维护注意事项

- LAVA YAML 中的构建产物 URL、PR metadata 和测试套件版本目前是固定值；更新测试目标时需要同步检查。
- 不要在配置文件中新增明文凭据。敏感信息应通过 GitHub Actions secrets 或受控的凭据机制提供。

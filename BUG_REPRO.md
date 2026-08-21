# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

维护交接单从 pending 确认时，数据库状态已经是 confirmed，调用方却收到 version conflict，重试又变成非法状态。此次先分析，不要修改代码；请用实际影响行数和服务判定还原成功写入被报成失败的过程，交接生产代码不改，确认流程测试与乐观锁配置都留在复现状态。

## 含 Bug 版本

- 仓库：zhanglei10281852-gif/embodied-fleet-task-24
- 仓库地址：https://github.com/zhanglei10281852-gif/embodied-fleet-task-24.git
- parent SHA：a9493c753146d304a14b78d303163252febd8de0

## 复现步骤

```bash
git clone -- https://github.com/zhanglei10281852-gif/embodied-fleet-task-24.git bug-repro
cd bug-repro
git checkout --detach a9493c753146d304a14b78d303163252febd8de0
go test ./internal/handover -run ^TestHandover_Confirm$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/handover -run ^TestHandover_Confirm$ -count=1
--- FAIL: TestHandover_Confirm (0.02s)
    handover_test.go:78: confirm: conflict: handover_document 13965ccf-1ac7-4141-87fe-61606339d003 version conflict at 1
FAIL
FAIL	github.com/zhanglei10281852-gif/embodied-fleet-go/internal/handover	0.025s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/handover -run ^TestHandover_Confirm$ -count=1
--- FAIL: TestHandover_Confirm (0.46s)
    handover_test.go:78: confirm: conflict: handover_document 6c109118-5303-427e-84c4-9b5be0044f64 version conflict at 1
FAIL
FAIL	github.com/zhanglei10281852-gif/embodied-fleet-go/internal/handover	0.747s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

诊断必须定位 internal/store/handover_repo.go 的 SQLiteStore.UpdateHandoverStatus 与 internal/handover/service.go 的 Service.Confirm，说明 SQL 成功写入却返回零影响行后，服务如何将其误判为版本冲突。需用实际影响行数、Confirm 返回错误和重读状态 confirmed 的证据还原因果，目标仓库代码、测试和配置零改动。

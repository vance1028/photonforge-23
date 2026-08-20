# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

服务停机的 context 已经取消，到期漂移告警查询仍访问 PostgreSQL 并成功返回新待办。先不要修改目标仓库代码。请证明取消后的调用确实到达数据库，再沿服务与存储边界定位取消信号消失的环节，结论要同时包含运行记录和代码路径；代码、测试、配置全程不动。

## 含 Bug 版本

- 仓库：vance1028/photonforge-23
- 仓库地址：https://github.com/vance1028/photonforge-23.git
- parent SHA：1b6fd7106c8a3294194c9157c2243e04c540d58f

## 复现步骤

```bash
git clone -- https://github.com/vance1028/photonforge-23.git bug-repro
cd bug-repro
git checkout --detach 1b6fd7106c8a3294194c9157c2243e04c540d58f
go test ./internal/service -run "^TestDueDriftAlertQueryPreservesCancellation$" -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run "^TestDueDriftAlertQueryPreservesCancellation$" -count=1 -v
=== RUN   TestDueDriftAlertQueryPreservesCancellation
    intervention_context_contract_test.go:29: error=<nil>
--- FAIL: TestDueDriftAlertQueryPreservesCancellation (0.00s)
FAIL
FAIL	photonforge-calibration/internal/service	0.003s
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
$ go test ./internal/service -run "^TestDueDriftAlertQueryPreservesCancellation$" -count=1 -v
=== RUN   TestDueDriftAlertQueryPreservesCancellation
    intervention_context_contract_test.go:29: error=<nil>
--- FAIL: TestDueDriftAlertQueryPreservesCancellation (0.00s)
FAIL
FAIL	photonforge-calibration/internal/service	0.155s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

准确定位唯一根因，说明错误行为如何沿实际调用链造成题面症状，并提供可复核的运行、代码和数据库或并发时序证据；目标仓库生产代码、测试和配置零改动。
准确结论必须匹配预先冻结的文件、符号、错误行为和完整因果机制。

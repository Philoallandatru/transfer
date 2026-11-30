# pytest 框架、插件与 CI

按受影响的 pytest 运行阶段检查。公共设施变更要抽查它的下游用法，例如最内层 `conftest.py`、一个独立运行的用例和 CI 主入口。

## Fixture 生命周期与隔离

- 追到**资源取得、setup、yield 和清理**。fixture 在 `yield` 前抛出异常，其 `yield` 之后的代码不会执行。需要在后续 setup 失败时仍回收已取得资源的，取得成功后立即注册 finalizer、进入上下文管理器，或拆成各自取得并清理资源的 fixtures。检查失败重试是否会撞上泄漏的进程、数据库数据或端口。 [pytest fixture 清理](https://docs.pytest.org/en/stable/how-to/fixtures.html#teardown-cleanup-aka-fixture-finalization)
- 追依赖和可见范围。`session`、`module` 和 `autouse` fixture 的改动可能影响同目录或更多用例。共享可变连接、对象、环境变量和缓存时检查隔离、恢复和随机顺序，定位哪些 case 可单独运行。检查 `conftest.py` 相邻目录的覆盖和重名 fixture。 [pytest fixture 参考](https://docs.pytest.org/en/stable/reference/fixtures.html)
- 仓库启用 **pytest-xdist** 时，`session` 级 fixture 可能在多个 worker 执行。按 `worker_id` 或测试运行标识隔离文件、端口和数据，确实需要单次初始化时验证进程间协调。动态参数集需在 worker 之间保持相同的数量与顺序。 [xdist 生命周期](https://pytest-xdist.readthedocs.io/en/stable/how-to.html#making-session-scoped-fixtures-execute-only-once) · [xdist 已知限制](https://pytest-xdist.readthedocs.io/en/stable/known-limitations.html)
- 仓库启用 **pytest-asyncio** 时，核对安装版本、`asyncio_mode`、fixture 生命周期与 event-loop scope。确认资源创建、使用和关闭在预期 loop 上，以及取消或超时时后台任务能被等待和清理。 [pytest-asyncio 概念](https://pytest-asyncio.readthedocs.io/en/stable/concepts.html)

## 收集、导入与插件契约

- 对照 CI 的命令、工作目录和配置来源，检查 `testpaths`、`python_files`、`addopts`、`-k`、`-m`、收集过滤和插件加载。`rootdir` 用来定位 node ID 等元数据，导入路径由实际入口、import mode 和配置决定。`python -m pytest` 会把当前目录加到 `sys.path`，所以复核导入问题时使用项目的原入口。 [pytest 配置](https://docs.pytest.org/en/stable/reference/customize.html) · [pytest 导入机制](https://docs.pytest.org/en/stable/explanation/pythonpath.html)
- 用依赖锁和 CI 最低版本验证配置。`pytest.toml` 和 `[tool.pytest]` 是 pytest 9.0 新增入口，`[tool.pytest.ini_options]` 从 6.0 起可用。遇到多个配置候选，看运行输出的 `configfile`，配置文件优先级与目录都可能改变生效的规则。 [pytest 配置文件格式](https://docs.pytest.org/en/stable/reference/customize.html#configuration-file-formats)
- 插件或 hooks 改动要对应实际运行阶段和公开规范。影响收集过滤时，检查 node ID、deselect 通知和未匹配路径。影响 `pytest_runtest_makereport` 时，分别检查 setup、call、teardown 的结果。注册 CLI 选项、marker 或 fixtures 时查看与项目其他插件一起加载是否冲突。 [pytest hooks](https://docs.pytest.org/en/stable/how-to/writing_hook_functions.html) · [pytest API](https://docs.pytest.org/en/stable/reference/reference.html#pytest-collection-modifyitems)
- 用 `pytester` 构造最小的临时项目来验证插件的命令行契约，例如选项缺省和开启两种路径、退出码、收集或 skip 结果。涉及真实插件安装、入口点或者跨进程差异时，需要相应的安装态或 subprocess 验证。依赖 `assert_outcomes()` 的测试要知道它解析终端摘要。 [pytest 插件测试](https://docs.pytest.org/en/stable/how-to/writing_plugins.html#testing-plugins)

## CI 验收

1. **先验证选中了什么。** 用项目入口加 `--collect-only -q` 核对预期节点。对数据驱动用例，还要检查执行阶段的 `passed/failed/skipped/xfailed/xpassed/deselected`。统计收集数量时，区分有实际参数的节点和空参数集生成的占位节点。
2. **再验证失败能否传递。** pytest 退出码 `1` 表示有测试失败，`5` 表示没有收集到测试。检查重定向或当前 shell 的管道退出码、`|| true`、退出码转译、矩阵跳过和报告聚合是否改变了 CI 的最终状态。用户指定某个可选 suite 时，按项目政策解释空集。 [pytest 退出码](https://docs.pytest.org/en/stable/reference/exit-codes.html)
3. **观察受影响的路径。** 从版本矩阵、真实运行环境和变更点挑必要的验证，例如单跑与同组跑、串行与 xdist、Windows 与 Linux、插件启用与关闭。覆盖率变化用于找未走到的分支，继续核对断言是否能区别正确和错误结果。 [Coverage.py 分支覆盖率](https://coverage.readthedocs.io/en/latest/branch.html)

使用项目允许的测试资源。需要外部环境、服务或设备的用例，核对现有 CI 任务和配置后再选择运行证据。记录执行命令、退出码、范围和未执行部分。

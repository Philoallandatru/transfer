# Python 编码与 pytest 测试用例

## Python 代码

- **用项目约定核对变更。** 以同目录代码及配置的 formatter、lint 和类型规则为准。名字体现行为和数据含义，输入输出和失败语义清楚。公开的 fixture、helper 或插件新增参数时，说明默认行为、返回值和可能的异常。格式由既有工具检查。 [PEP 8](https://peps.python.org/pep-0008/) · [PEP 257](https://peps.python.org/pep-0257/)
- **沿失败路径读资源和状态。** 注意可变默认参数、模块级可变状态、吞掉异常、异常处理中覆盖原始错误，以及成功或失败时缺少回收。检查配置解析是否把合法的 `0`、`False` 或空字符串当成缺省。库和框架代码用显式异常校验调用者输入，Python 在 `-O` 下会移除普通 `assert`。pytest 测试中的断言按测试行为单独判断。 [Python 函数默认参数](https://docs.python.org/3/tutorial/controlflow.html#default-argument-values) · [Python assert 语句](https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement) · [pytest 断言](https://docs.pytest.org/en/stable/how-to/assert.html)
- **核对支持矩阵。** 新增语法、标准库和 pytest/plugin API 要符合 `requires-python`、依赖约束与 CI。新增抽象或 helper 需要能看出它承担的职责，并保留调用方正在依赖的默认行为。

## 断言和用例

| 审查点 | 用实际反例验证 |
|---|---|
| 断言是否捕获回归 | 想一个会令结果错误的输入、改动或异常。检查断言是否真的观察到返回值、状态、事件或副作用。只验证 `result is not None` 可能漏掉字段错误，测试里的期望值也应来自业务契约或独立样例。 |
| 异常测试是否在正确位置失败 | 将 setup 和断言外的无关逻辑移出 `pytest.raises`，用预期异常类型覆盖会触发它的调用。异常消息属于契约时再查 `match=`，其值是正则。捕获 `Exception` 的大代码块可能把 setup 的 `TypeError` 算成通过。 [pytest raises](https://docs.pytest.org/en/stable/how-to/assert.html#assertions-about-expected-exceptions) |
| 参数和边界是否有效 | 看正常、边界、非法输入和失败路径是否覆盖本次改动。用例共享 list 或 dict 时检查突变，pytest 不复制参数。外部数据生成用例时核实非空条件，以及空集会被标成 skip、xfail 还是收集失败。 [pytest 参数化](https://docs.pytest.org/en/stable/how-to/parametrize.html) |
| Mock 是否接到真实调用点 | 在被测代码**查找该名字的模块**打补丁。若 `service.py` 写 `from network import send`，应 patch `service.send`。可用 `autospec` 约束调用签名、用 `spec_set` 限定属性。异步依赖需要证明发生 await 时，用 `assert_awaited*`。检查替身是否保留与本次改动相关的依赖契约。 [Python mock](https://docs.python.org/3/library/unittest.mock.html#where-to-patch) |
| 跳过和预期失败是否精确 | `skip` 和 `importorskip` 用于明确环境约束，`xfail` 需要对应已知失败。核对是否只影响目标用例，是否掩盖无关失败，以及 CI 是否需要在意外通过时失败。结合项目配置使用 `raises=`、`strict=True` 和原因。 [pytest skip / xfail](https://docs.pytest.org/en/stable/how-to/skipping.html) |

## 可读性和可复现性

- 用例名体现场景和预期。准备、执行、断言在阅读上容易辨认。通过 `pytest.param(..., id=...)` 区分难定位的参数组合，保留业务上有意义的负例。一起表达同一行为的多条断言可以留在同一个用例。
- 让时间、随机数、文件路径和外部结果可控制。按问题选择 `tmp_path`、`monkeypatch`、固定种子或待就绪信号。对浮点数和时间选择有业务依据的容差或有截止时间的等待，检查失败能留下环境和输入证据。 [pytest Flaky tests](https://docs.pytest.org/en/stable/explanation/flaky.html) · [monkeypatch](https://docs.pytest.org/en/stable/how-to/monkeypatch.html)
- 对修复类 PR，最有价值的证据通常是同一个回归用例在修复前失败，在修复后通过。如果无法切换基线验证，给出具体失败条件并注明来自静态阅读。 [Google 代码审查检查项](https://google.github.io/eng-practices/review/reviewer/looking-for.html)

---
name: python-pytest-review
description: 审查 Python 与 pytest 测试框架的代码、Git diff 和 PR。用于 Python 编码规范、测试有效性、fixtures、参数化、pytest 插件、测试收集和 CI 质量门禁的审查。
---

# Python / pytest Code Review

审查变更会不会破坏实际行为、漏测回归、污染测试资源，或使 CI 给出误导性结果。每条评审意见都要让作者知道出错的条件、影响和可验证的修复方向。

## 审查流程

1. **确定变更边界。** 对 PR 或分支审查核实基线和 HEAD 的 SHA，按 PR 对应的 merge-base 看 `git diff <base-sha>...<head-sha>`。对单一提交、已暂存变更或工作区按用户给出的范围取 diff。读变更附近的调用方、公共 fixtures、配置和 CI 入口。只有代码片段时在可见范围内评审。
2. **对照需求和项目规范。** 从 PR 描述、关联需求、仓库文档和现有用法确认预期行为。检查 `AGENTS.md`、`CONTRIBUTING.md`、`CODING_STANDARDS.md`（如存在），以及 `pyproject.toml`、锁文件、pytest 配置和 CI 矩阵。项目约定优先，PEP 8 用于补充。需求缺失时继续审查可确认的行为，并标明尚未核实的需求边界。
3. **检查测试与框架的真实行为。** 阅读 [Python 与测试用例](references/python-and-tests.md) 检查 Python 写法、断言、异常、参数化和 mock。改动涉及 `conftest.py`、公共 fixtures、pytest 配置、插件、并发、异步或 CI 时，再读 [pytest 框架与 CI](references/framework-and-ci.md)。先看行为、兼容性和测试信号，再看项目约定的可维护性。需要核实规则原文或版本差异时查 [官方依据](references/review-sources.md)。
4. **核验最可能的回归。** 有可用环境时沿用仓库或 CI 的实际入口，先验证受影响的测试节点和关键失败路径，再按改动范围扩大。收集、筛选或并行相关变更，核对实际收集的节点、执行结果和退出码。只做静态审查时写明依据和未验证项。

## 输出

- 先列发现，按影响排序。每条用 `[P0–P3]`、可跳转的文件和行号，说明**触发条件、实际影响、修复方向**。定位在改动处，引用源码、项目规则或验证结果。Codex 支持行内评论时可附对应的 `::code-comment`。
- P0 是证据明确、影响广泛的严重错误。P1 是核心行为回归或重要质量门禁失效。P2 是范围有限的可复现问题。P3 是低影响但可落实的改进。格式由项目的 formatter 和 linter 处理，个人偏好作为可选备注。
- 测试缺口要指出具体会漏掉的场景和用户可见后果。没有证据的可疑点记为待验证。无可报告问题时直说，再列审查范围、实际运行的命令和结果。只有用户要求发布评论时才操作 PR 平台。

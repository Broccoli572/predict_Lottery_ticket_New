# predict_Lottery_ticket_New 项目协作

默认用简体中文沟通、写注释和文档。尊重既有 API 命名及用户指定的交付语言。先定位受影响的代码与测试，复用现有结构，持续推进到可验证的结果。

## 修改边界

- 可回退的项目内选择直接处理，在交付时简述重要假设。影响数据口径、公共接口或默认行为的假设写入 `ASSUMPTIONS.md`。模块边界、迁移或长期取舍记录在 `docs/decision_record.md`。
- 文件操作限于项目内。先核对已有改动，删除或覆盖前备份，保护用户未提交的工作。不可逆操作、外部写入、提交、推送和发布各自需要相应授权。只暂停缺少授权的步骤。
- 局部修复从最小复现开始。公共函数提供 docstring 和使用示例，内部注释解释非显然约束。用户可调用的脚本支持 `-h/--help`，失败返回非零状态并给出中文排错建议。

## 环境和检查

1. 先核对解释器和锁定依赖。`environment.yml` 声明 Python 3.11、`predict_lottery` 和 `requirements.lock.txt`。Makefile 默认激活 `python311`，`make setup` 与远端 CI 使用 `requirements.txt`。依赖变更需核对两条安装路径。复用已匹配环境，不自动重建或改动全局环境。
2. 先跑相关测试，如 `python -m pytest tests/test_config.py -q`。从失败日志复制完整节点 ID 交给 pytest 重跑，按名称筛选用 `python -m pytest tests -k "<实际关键字>" -q`。未选中测试不能算通过。缺陷补回归，单测覆盖算法、转换、边界和异常，关键流程补集成测试，性能敏感变更补基准。
3. 交付或 PR 前执行 `make ci` 和 `make run`。前者运行 Ruff、mypy、pytest 和建目录，后者运行 `examples/quick_start.py`。格式先用 `black --check src scripts tests examples`，`make fmt` 会写文件，只格式化本次授权范围。保留严格类型要求，用 `mypy --strict src scripts` 核对。
4. 验收要求 `src` 行覆盖率 ≥ 80%。核对实测结果，缺少数据时标记未验证。可直接执行 `python -m pytest tests --cov=src --cov-report=term-missing --cov-report=xml --cov-fail-under=80`。已有同一版本的完整结果可复用。
5. 若 Conda 激活或 Windows 命令不兼容，在匹配环境直接运行相应检查（含 `ruff check src scripts tests examples` 和示例），列明被阻塞的 Make 目标。保留原始退出码。不能将替代检查记为原命令成功。
6. 远端以 [.github/workflows/ci.yml](.github/workflows/ci.yml) 的 Python 矩阵、Black、Flake8 和 pytest 为准。镜像构建有独立分支条件。本地建目录不代表镜像已构建。分开报告本地与远端结果，任一必需检查失败阻断合入。

## 安全和数据

- 使用最小权限。用配置文件、环境变量或密钥管理服务注入配置并校验类型，敏感配置缺失时明确失败。禁止硬编码密钥和绝对路径。集中处理错误，记录关键操作，受控日志中的堆栈也需脱敏。
- 外部调用由配置开关和域名白名单控制。共享 HTTP 客户端处理超时、重定向目标校验、熔断、错误码与指标。仅对幂等或具备去重保障的请求做有限重试。
- 集成测试优先使用替身或本地容器。涉及数据库时用迁移脚本，涉及队列或缓存时提供可复现的本地依赖。

## 交付

常规回复说明改动、实测结果、未执行项和风险。用法变更更新 README，发布时维护 CHANGELOG。新建工程或正式交付时参考[交付指引](docs/agent-delivery.md)。获准提交时采用 Conventional Commits，描述用中文。

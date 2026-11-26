# 多站采集申请的条件推进与分支补偿

deps 是本申请内的先决动作，reversible 表示外部支持撤回。apply 与 undo 使用相互独立的本地尝试身份，effect 是外部实际结果身份。 deps 表示前一动作的实际结果要保留到依赖者解除使用；它不同于仅提供排序的时间约定。

## 输入消息

每个 JSONL 文件是一段独立输入记录。每行包括整数秒点 at、消息名称 kind 与对象 record。at 代表中间件收到消息的时刻，同一秒内按行序提交。业务时间和对应回执引用写在 record 中。

- **request**　id 和 steps，元素含 action/deps/reversible。
- **claim**　id/action 与 attempt 请求一次正常动作。
- **done**　attempt 报 applied、no_effect 或 unknown，applied 需 effect。
- **stop**　id 撤销申请。
- **undo**　id/action/effect 请求补偿，另带 attempt。
- **undone**　attempt 报 removed、failed 或 unknown。 failed 表示证实未撤回，后续可用新尝试。
- **inspect**　看 id。
- **restart**　进程重启。

## 示例

- late-effect-changes-compensation.jsonl
- release-after-no-effect.jsonl

## 读取演练资料

运行环境为 Python 3.11，只使用标准库。在根目录运行以下命令可核对文件格式及读取接口。

    python3 scenario_reader.py examples
    python3 -m unittest discover -v

资料读取器会按文件统计各类参与方消息的数量。演练记录只描述各参与方交给系统的输入。

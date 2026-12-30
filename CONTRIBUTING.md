# 参与 ONQ 设计

目前欢迎对测量字段、隐私边界和可复算性提出建议。请用虚构数据说明问题，示例域名使用 `example.com` 或其子域。暂不接收真实测速、订阅或个人资料。

## 本地检查示例

在仓库根目录使用 Python 3。第一段只用标准库，核对源数据、时间及数量。第二段需要本地环境提供支持 Draft 7 和格式检查的 `jsonschema` 4.18 或更高的 4.x 版本，可通过 `python3 -m pip install "jsonschema[format]>=4.18,<5"` 在独立虚拟环境中安装。

```sh
python3 - <<'PY'
import json
from datetime import datetime
from pathlib import Path
from statistics import median

def read(path):
    return json.loads(Path(path).read_text(encoding="utf-8"))

post = read("examples/airport.json")
archive = read("examples/archive.json")
assert archive["data"] == post
meta = archive["metadata"]
created = datetime.fromisoformat(meta["created_at"].replace("Z", "+00:00"))
assert int(created.timestamp()) == 1798761600
rounds = post["measurements"]
nodes = [n for r in rounds for n in r["nodes"]]
ok = [n["delay_ms"] for n in nodes if n["status"] == "success"]
assert (len(rounds), len(nodes), len(ok), median(ok)) == (2, 6, 4, 54)
print("Sample counts and provenance match")
PY
```

```sh
python3 - <<'PY'
import json
from pathlib import Path
from jsonschema import Draft7Validator, FormatChecker
from referencing import Registry, Resource

def read(path):
    return json.loads(Path(path).read_text(encoding="utf-8"))

submission = read("schemas/submission-v1.schema.json")
archive = read("schemas/archive-v1.schema.json")
assert archive["properties"]["data"]["$ref"] == "submission-v1.schema.json"
registry = Registry().with_resource(
    "submission-v1.schema.json", Resource.from_contents(submission)
)
for schema, example in [(submission, "airport"), (archive, "archive")]:
    Draft7Validator.check_schema(schema)
    Draft7Validator(schema, registry=registry, format_checker=FormatChecker()).validate(
        read("examples/" + example + ".json")
    )
    print(example, "OK")
PY
```

## 改动检查清单

- 改动字段时一起修改[协议](docs/submission.md)、Schema、示例及相关说明。测试单轮、多轮、重名脱敏节点、超时和全部失败。
- 保证样例没有真实网络地址、账号、私人路径、密钥或设备标识。文档中的时间、账号编号和测量结果只用虚构值。
- 说明变动是否影响旧数据。若改变统计口径，提供同一合成输入变更前后的可复算结果。
- 归档目录只接纳经过审核的投稿。不要把 SQLite、临时数据库、私有配置或调试日志放进仓库。

投稿协议定义用户未来如何创建 Issue，和修改代码、文档的贡献流程分开。审核周期、合并规则和数据许可将在开放真实投稿前明确。

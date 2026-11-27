# 科研应用离任权限核对与纠正

设备柜与预约应用定期向管理人提供成员与归属读取结果。目录公布各任职的状态，项目负责人可以按应用处理。 本地只读资料采用合成记录。

## 运行资料端

使用 Python 3.11 和标准库。在项目根目录可以运行以下命令。

```sh
python3 -m exchange list
python3 -m exchange read identity_links
python3 -m unittest discover -s tests -v
```

若要通过 HTTP 读取，运行 `python3 -m exchange serve`，在 `127.0.0.1:8765` 上访问 `GET /sources` 获取资料名称，`GET /sources/identity_links` 读取相应资料。命令和 HTTP 返回同一份 JSON。业务记录位于 `fixtures/`，测试检查资料格式和本机来源端的读取协议。

## 来源数据

每份资料都是 JSON 记录数组，日期时间采用 UTC。历史事实与到达时间分别记录时，字段含义见下文。演练中的人、机构、地块、凭据与回执均为合成。

- `identity_links` 是已核定的目录与应用账号对照，`appointments` 是按任职的状态修订。 `reads` 每行标记对方宣布的总页数、读取号和实收的页序。页数不齐表示不能证明完整，已到的明确记录仍可用。
- `app_memberships` 中 `supports` 是目录授予的任职引用。手工授予可在 `manual_exceptions` 中有单独的批准和复核期限。预约系统 `calendar` 的修订覆盖整组，后续读取遇到更高修订时，以更高修订的人工动作和成员范围为准。电子柜 `locker` 接受单成员移除。
- `write_receipts` 与 `write_members` 通过 `request` 关联，`accepted` 仅表示对端排队，`applied` 表示更正已经执行，`manual-remove` 是应用管理员自己的处置。合成回执可用来驱动本地的异步应用入口。

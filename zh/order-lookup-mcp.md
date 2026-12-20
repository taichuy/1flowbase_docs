# 用 MCP 查订单，验证客服能读、访客被拒

两个账号都能列出 `read_demo_orders`，它们能看到同一笔订单吗？在 1flowbase v0.6.15 的本机测试里，客服查到了 1048 的状态，访客的调用失败，没有拿到订单内容。单看工具目录无法判断数据权限。

先[录入三笔虚构订单](https://1flowbase.taichuy.com/zh/docs/order-entry-page/)。还需要一个能管理角色、用户和 MCP 的管理员，以及两个独立的测试账号。这里用 HTTP MCP 客户端发起请求，前面的建表和录单可以单独完成。

> 只在隔离的练习环境操作。下面给角色开启通用查看，并让它读取本空间的示例订单。`filter` 可以表达多种条件，默认返回字段也可以被调用方调整。涉及真实客户时，要由服务端限制可查订单、可用条件和返回字段，先审查角色在其他表上的权限。

## 1. 用两个普通账号验证权限

在 **设置 → 权限管理** 新建 `Demo Support`（`demo_support`）和 `Demo Guest`（`demo_guest`）。不设为默认角色，关闭自动授权。切换标签后，先看标题是不是打算修改的角色，再保存。

1. 在 **表-通用配置** 选 Demo Support。只勾 **查看**，默认范围保留 **仅自己**，新增、更新、删除都不开。点 **保存数据权限**。
2. 在 **表-单独配置** 重新选 Demo Support。找到 Demo Orders 一行，把 **查看** 改为 **本空间**，其他列保持原样，再保存。这样客服才看得到上一节由管理员录入的订单。
3. Demo Guest 保持未开启查看。在 **用户管理** 创建两个练习用户，编辑各自的直接角色，移除默认 Member，只保留各自对应的角色。

![客服的通用策略只启用查看，默认范围为仅自己](../assets/docs/orders/zh-general.png)

![Demo Orders 这一行将查看范围设为本空间，更新和删除继承关闭的默认策略](../assets/docs/orders/zh-perm-row.png)

**先检查数据层。** 用两个独立的浏览器会话分别登录。保持同一主机和端口，把浏览器地址中域名后面的部分换成下面这一行，只访问自己的测试机。它按订单号查 1048。

```text
/api/runtime/models/orders_demo/list?filter=%7B%22order_id%22%3A%7B%22%24eq%22%3A%221048%22%7D%7D
```

客服应看到一条记录，访客应收到 403。我们最初只改了单表范围，两边都报 `data_model_scope_not_granted`。补上第一步的通用查看后，客服才返回 200。如果仍被拒绝，回到数据源中编辑 Demo Orders，在「权限」里核对当前工作空间是否已启用。不要为这次测试开启 `system_all`。

## 2. 创建一个只做查询的工具

回到管理员窗口，打开 **设置 → MCP 管理 → Tool 配置 → 新增**。

1. 名称填 `Read demo orders`，工具 ID 填 `read_demo_orders`，保留系统生成的描述 ID，状态选启用。简短描述可填「按订单号查询示例订单的状态和预计送达日」。
2. **默认返回字段白名单** 填 `["/items/0/status","/items/0/eta","/total"]`。选择 **接口** 时找 `GET /api/runtime/models/orders_demo/list`。
3. **输入映射 → 获取接口参数**。在接口层将 `filter` 设为必填。切到映射层，选择 `filter` 后点 **添加**，MCP 参数同名、类型为字符串、必填。只添加这一项，说明里给出下方示例。
4. **输出映射 → 获取返回结构**。到 **调试**，在 `filter` 输入框里直接填下面一行并点 **运行**。

```json
{"order_id":{"$eq":"1048"}}
```

![输入映射只保留 filter，勾选必填](../assets/docs/orders/zh-input-map.png)

先确认 `total` 为 1，再把 1048 改成 1099 运行一次。没有匹配记录时，原始结果有空数组 `items` 和 `total: 0`。检查后保存工具。

![管理员调试编号 1099，返回空数组和 total 为 0](../assets/docs/orders/zh-debug-empty.png)

## 3. 让客户端只看到这一个业务工具

在 **MCP 实例 → 新增** 填实例 ID `order_reader`，名称 `Demo order lookup`，状态启用，入口保留 `/`。保存后打开 **目录编辑**，选根目录 **/ → 挂载 Tool → Read demo orders**。保存节点，再保存目录。列表中这个实例应为 **0 组、1 个工具**。

![目录编辑器将 read_demo_orders 挂在 order_reader 实例的根目录](../assets/docs/orders/zh-mount.png)

从 **连接客户端** 复制端点，结尾应是 `/api/mcp/order_reader`。让两个用户各自在 **设置 → API key** 创建一枚绑定自己角色的短期密钥。如果练习账号看不到这个入口，可在两个练习角色的 **后台设置** 中检查「API 密钥认证」，只给个人密钥管理所需的操作。

按[客户端接入指南](https://1flowbase.taichuy.com/zh/docs/quickstart-mcp/)的第四步分别配置两个独立客户端或配置环境。使用同一个端点和各自的凭据，跳过复制官方实例的步骤。不要把管理员密钥交给助手，也不要把密钥写进对话。

## 4. 读取结果，区分空值、空列表和拒绝

以下每段都是对应工具的参数。先在客服会话里用 `mcp_list` 列根目录。

```json
{"path":"/"}
```

再用 `mcp_get` 看该实例要求的输入。

```json
{"tool_id":"read_demo_orders"}
```

本次返回 `des_id_required: false`、`call_parameters: []`。多传 `des_id` 会报 `Call parameter not open for this tool`。若你的实例要求描述 ID，按它返回的契约填写。

用 `mcp_call` 查询。这里 `filter` 放在外层 JSON 中，里面的双引号需要转义。

```json
{"tool_id":"read_demo_orders","arguments":{"filter":"{\"order_id\":{\"$eq\":\"1048\"}}"}}
```

| 身份与编号 | 这次的实际返回 | 可以告诉提问者什么 |
| --- | --- | --- |
| 客服 · 1048 | `shipped`、`Friday`、总数 1 | 已发货，预计周五送达 |
| 客服 · 1050 或 1051 | `packing`、`eta = null`、总数 1 | 打包中，送达日未定 |
| 客服 · 1099 | 首条记录路径不存在，续读总数为 0 | 当前可见范围内没有匹配记录 |
| 访客 · 1048 或 1099 | HTTP 200，JSON-RPC 报 `Tool execution failed`，没有订单内容 | 本次查询失败，不能推断订单是否存在 |
| 未带密钥或撤销后的密钥 | HTTP 401 | 先检查凭据 |

**为什么 1099 会有 `field_not_found`？** 默认字段里有 `/items/0/status`，空数组里没有第一项。若调用已成功并带有 `detail.result_ref`，用同一账号调 `mcp_result`，将占位符换成本次返回的引用，只取总数。

```json
{"result_ref":"<detail.result_ref>","response_fields":["/total"]}
```

最后在独立的访客会话重复上述查询。只看 HTTP 200 或目录里出现工具名，都不足以说明能读到记录。若访客看到订单，立即停用这个测试实例，核查角色继承和凭据归属。

## 5. 收尾

分别撤销两枚测试密钥，移除客户端中的测试配置，再停用 `order_reader` 和演示表 API。本次撤销后，两枚密钥再请求目录均得到 401。其他工具的授权边界可按[工具权限检查指南](https://1flowbase.taichuy.com/zh/docs/mcp-tool-checks/)继续验证。

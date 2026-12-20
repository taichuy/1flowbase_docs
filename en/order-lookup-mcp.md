# Test MCP order lookup with a support account and a guest

Both accounts could list `read_demo_orders` on our local 1flowbase v0.6.15 installation. Only the support account could read order 1048. The guest received an execution error with no order data. A tool appearing in a catalog tells you very little about access to the records behind it.

Start with [three fictional orders](https://1flowbase.taichuy.com/docs/order-entry-page/). You need an administrator who can manage users, roles and MCP, plus two separate practice accounts. We tested the example over HTTP MCP. The first two lessons work without any client.

> Use an isolated practice installation. The role below gets a general read capability and can view the workspace's sample orders. The `filter` parameter can express multiple conditions and callers can change the default output selection. Before handling real customers, enforce allowed orders, predicates and output fields on the server. Review the role's access to other tables as well.

## 1. Test two ordinary accounts

In **Settings → Permission management**, create `Demo Support` (`demo_support`) and `Demo Guest` (`demo_guest`). Leave automatic grants and default role selection off. Check the selected role's name whenever you switch tabs. Some labels in this release appear in Chinese even with English selected.

1. Select **Table - General configuration** and then Demo Support. Enable only **View** (`查看`). Keep the default at **Own** (`仅自己`). Leave create, update and delete off. Click **Save data policy**.
2. Under **Table - Single configuration**, reselect Demo Support. On the Demo Orders row, change **View** to **Workspace** (`本空间`) and save again. This lets support see the orders the administrator created in the previous lesson.
3. Leave View disabled for Demo Guest. In **User management**, create two test users. Edit their direct roles, remove the default Member role and leave each user with only their corresponding test role.

![The support role has View enabled with Own as its default scope](../assets/docs/orders/en-general.png)

![The Demo Orders row sets View to Workspace while update and delete inherit the disabled defaults](../assets/docs/orders/en-perm-row.png)

**Check the data layer first.** Sign in to the two accounts in separate browser profiles. On your own test installation keep the same origin and replace the path after the host and port with this request for order 1048.

```text
/api/runtime/models/orders_demo/list?filter=%7B%22order_id%22%3A%7B%22%24eq%22%3A%221048%22%7D%7D
```

Support should get one record and the guest should get 403. We initially set only the table scope and both accounts got `data_model_scope_not_granted`. Enabling the general View action fixed the support account. If the request still fails, edit Demo Orders in the data source and check that the current workspace is enabled under Permissions. Leave `system_all` off.

## 2. Create a read-only lookup tool

As the administrator, open **Settings → MCP management → Tool configuration → New**.

1. Enter `Read demo orders` as the name and `read_demo_orders` as the Tool ID. Keep the generated Description ID and enable the tool. A short description such as “Look up status and ETA by demo order number” will do.
2. Set **Default response field allowlist** to `["/items/0/status","/items/0/eta","/total"]`. Under **Interface** select `GET /api/runtime/models/orders_demo/list`.
3. In **Input mapping**, click **Get interface parameters**. Mark `filter` required in the interface layer. In the mapping layer, select `filter` and click Add (`添加`). Keep the same MCP parameter name, use a required string, and include the example below in its description. Map just this one parameter.
4. Under **Output mapping**, click **Get result structure**. Go to **Debug**, enter the following line directly in `filter` and click Run (`运行`).

```json
{"order_id":{"$eq":"1048"}}
```

![The input mapping has a single required filter parameter](../assets/docs/orders/en-input-map.png)

Check for `total` equal to 1. Change 1048 to 1099 and run it again. The raw response should have an empty `items` array and `total: 0`. Save the tool.

![Debugging order 1099 returns an empty items array and a total of zero](../assets/docs/orders/en-debug-empty.png)

## 3. Mount just this business tool

Under **MCP instances → New**, use `order_reader` as the instance ID, `Demo order lookup` as the name and `/` as the entry path. Enable and save the instance. Open **Directory editor**, select the root **/ → Mount Tool → Read demo orders**, save the node and then save the directory. Check for **0 groups and 1 tool** in the instance list.

![The directory editor shows read_demo_orders at the root of the order_reader instance](../assets/docs/orders/en-mount.png)

Copy the endpoint from **Connect client**. It ends in `/api/mcp/order_reader`. Each user should create a short-lived key bound to their own role in **Settings → API key**. If that menu is missing, review the test roles' **Backend settings** and grant only the actions needed to manage their own keys.

Use step 4 of the [client connection guide](https://1flowbase.taichuy.com/docs/quickstart-mcp/) with two isolated clients or profiles. Skip the steps for copying the built-in instance. Use the same endpoint and separate credentials. Keep administrator keys out of the clients and personal keys out of chat messages.

## 4. Distinguish a missing ETA, an empty list and a failed call

Each JSON block below contains arguments for the named tool. Start as Support and use `mcp_list` to browse the root.

```json
{"path":"/"}
```

Check the tool contract with `mcp_get`.

```json
{"tool_id":"read_demo_orders"}
```

Our instance returned `des_id_required: false` and `call_parameters: []`. Adding `des_id` caused `Call parameter not open for this tool`. Follow your own instance's contract if it requires a description ID.

Query the order with `mcp_call`. This time `filter` is a string inside a JSON object, so the inner quotes need escaping.

```json
{"tool_id":"read_demo_orders","arguments":{"filter":"{\"order_id\":{\"$eq\":\"1048\"}}"}}
```

| Account and order | What we observed | What you can say |
| --- | --- | --- |
| Support · 1048 | `shipped`, `Friday`, total 1 | Shipped, expected Friday |
| Support · 1050 or 1051 | `packing`, `eta = null`, total 1 | Packing, no ETA yet |
| Support · 1099 | First item missing, follow-up total 0 | No matching order in the caller's visible records |
| Guest · 1048 or 1099 | HTTP 200 with JSON-RPC error `Tool execution failed` and no order data | The lookup failed. The order's existence is unknown |
| Missing or revoked key | HTTP 401 | Check the credential |

**Why does 1099 produce `field_not_found`?** The default selection asks for `/items/0/status`. An empty array has no first item. If the operation succeeded and returned `detail.result_ref`, use `mcp_result` with the same account, replace the placeholder with the returned reference and request only the total.

```json
{"result_ref":"<detail.result_ref>","response_fields":["/total"]}
```

Repeat the lookup from a separate guest session and inspect the result body. HTTP 200 and a visible tool name are both possible when the business operation failed. If a guest sees an order, disable the test instance and check the role assignments and key ownership.

## 5. Clean up

Revoke both test keys, remove the test entries from your clients and disable `order_reader` and the demo table API. We got 401 for each key when listing the directory after revocation. Use the [tool access checklist](https://1flowbase.taichuy.com/docs/mcp-tool-checks/) to review other tools.

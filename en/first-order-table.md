# Create your first order table in 1flowbase

“Has order 1048 shipped?” To answer that question, start by deciding where to keep the order number, customer, status and delivery estimate. In this lesson you will create a table called `Demo Orders` and add those four fields. The next lesson puts an entry form on a page.

**Before you start** Sign in to an empty test installation with permission to manage data sources. [Install 1flowbase and sign in](https://1flowbase.taichuy.com/docs/docker-aliyun-deploy/) if needed. The examples were tested on the Windows native release v0.6.15. You can finish the first two lessons in the browser without a model, a key or a local file.

## 1. Create a table in the built-in data source

1. Open the gear menu and select **data source**. In the built-in data source row, click **View**. The name can appear as `主数据源` even in English.
2. Click **Create a new data table**. Select **General table**, set the title to `Demo Orders` and the Code to `orders_demo`.
3. Enable **Open API** in this test table's dialog so that a table block can request its records later. Leave the data source's global default alone. Access policies still apply.
4. Check the Code before you click **create**. You can edit the title later. The Code is fixed and identifies the table in the API.

![General table with the title Demo Orders, code orders_demo and Open API enabled](../assets/docs/orders/en-new-table.png)

## 2. Give the order number its own field

Find `orders_demo` in the table list. Choose **Edit → Fields → Add new field**. Start with the first row below. Select **short text**, check **Required** and the uniqueness option labeled **only** in this release, then click **Create fields** at the top right.

| Field title | Field Code | Rules | Sample value |
| --- | --- | --- | --- |
| Order number | `order_id` | Required, unique | 1048 |
| Customer | `customer` | Required | Bay Books |
| Status | `status` | Required | shipped |
| ETA | `eta` | Optional | Friday |

![Short text field for order_id with both Required and only selected](../assets/docs/orders/en-new-field.png)

Add the remaining three fields one at a time, using short text for each. Return to the table editor and click **save**. Text preserves leading zeros in an order number. Leaving ETA optional lets you record an order before the carrier provides an estimate.

The system assigns an `id` to each database record. A customer gives you an `order_id`. Keep both so that you can look up the number the customer knows.

## 3. Verify the saved fields

Search for `orders_demo` again. The general table in this example has **10 fields**, including six system fields. Open the editor and check the four codes you added and the unique constraint on `order_id`.

- **The Code already exists.** Confirm that it belongs to this exercise. If someone else owns that table, switch to a clean test installation.
- **Only system fields appear.** Create each field individually and save the table. Leave `id` and `scope_id` intact.
- **No order page appears in the sidebar.** The table stores records. You will add the menu entry in the next lesson.

Continue to [build an order entry page](https://1flowbase.taichuy.com/docs/order-entry-page/). If you finish here, keep the empty table for review and turn off its API when you are done.

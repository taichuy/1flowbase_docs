# Build an order entry page with a table and a form

Start with the [Demo Orders table](https://1flowbase.taichuy.com/docs/first-order-table/) and an account that can design pages. By the end you can click Add, submit an order and see all three records after a refresh. The steps below use the native Windows release v0.6.15.

![The finished table with three orders. Order 1048 shipped and two orders have no ETA](../assets/docs/orders/en-three.png)

## 1. Add the page in the sidebar

1. From settings, click **route** at the top to get back to the workspace. Click **UI** to enter design mode.
2. Use **Add menu** at the **bottom of the left sidebar**. Select **Add new page**, enter `Demo Orders` as the name, and open the new page from the sidebar.
3. Click **+ Create block** in the page. In the data section, choose **Table → Demo Orders**. You may see an empty table at first.

## 2. Choose what appears in the list

In the top right of the table, open **Configure fields**. Turn on Order number, Customer, Status and ETA. Open the menu again if it closes after each selection. Leave the system columns hidden.

![Four business columns enabled in Configure fields with the system columns turned off](../assets/docs/orders/en-checks-use.png)

Open **Configure actions** on the same table and turn on **Add** and **Refresh**. Leave Delete off. Hiding an action only changes the page. The next lesson covers access to the data.

## 3. Why is the Add dialog empty?

Stay in design mode and click **Add**. The first time you open this dialog you get a blank area to design. The columns you just chose control the list. You still need a form to enter data.

1. **Inside the dialog**, choose **+ Create block → Form → Current data model**. Creating the block on the outer page puts it next to the list instead.
2. At the bottom of the form, click **Configure fields** and turn on all four business fields again.
3. Open **Configure actions** on the form and enable **Submit**. Check that the dialog has four inputs and a Submit button.

![Form menu in the Chinese interface. The first submenu option is Current data model](../assets/docs/orders/form-menu.png)

![The four inputs and Submit button inside the Add dialog](../assets/docs/orders/en-fields-submit.png)

Close the dialog and click **UI** again to leave design mode. Reopen **Add** to enter an order.

## 4. Enter three sample orders

Click **Submit** after each row. Leave the last two ETA fields empty. Everything you need is in this table.

| Order number | Customer | Status | ETA |
| --- | --- | --- | --- |
| 1048 | Bay Books | shipped | Friday |
| 1050 | Sunset Store | packing | Leave blank |
| 1051 | River Books | packing | Leave blank |

The [optional CSV](https://1flowbase.taichuy.com/downloads/orders-sample.csv) contains the same three rows for reference. We entered each row in the form.

## 5. Check persistence and duplicates

- **Do the records stay put?** Refresh or reopen the page. Look up the order numbers in the list, in any order. Order 1048 should show `shipped` and `Friday`. Both 1050 and 1051 should show `packing` with no ETA.
- **Can you accidentally enter an order twice?** In this practice table, submit the first row again. We saw `duplicate key value violates unique constraint` and the form stayed open. Close it and check that the count is still three. If there is a fourth row, check the unique constraint on `order_id` in the previous lesson.

You can stop here if you only need a browser interface. To let an assistant look up delivery status, [create a read-only MCP tool and check guest access](https://1flowbase.taichuy.com/docs/order-lookup-mcp/). Once the exercise is over, leave design mode and disable the test table's API.

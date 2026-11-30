# Export a MySQL Table to XLSX

Read a MySQL table and create an XLSX workbook with the table’s real column names and data.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/export-mysql-table-to-xlsx.n8n.json)
<!-- template-actions:end -->

## Setup

1. Enter the table name in **Choose the table**. Use a name from the connection’s default database that Excel can use as a worksheet name, up to 31 characters. The template also reserves semicolons and braces.
2. Select the same MySQL credential in **Read the table columns** and **Read all table rows**. Use an account with read access to that table and configure TLS as appropriate for the database. [n8n MySQL credentials](https://docs.n8n.io/integrations/builtin/credentials/mysql/)
3. Run the workflow manually. Download the `data` binary from **Create the XLSX workbook** or pass it to your next node.

## Behavior

The workflow reads the table’s column names and all its rows, with no row limit in the SQL query. The output is named after the table with an `.xlsx` extension. The worksheet uses the same table name and the column order reported by MySQL. An empty table produces a workbook with the column headings. SQL NULL becomes an empty cell, and a row of NULL values stays in the workbook.

Dates, exact decimal values and large integers can be returned as text by the MySQL node. Structured values use JSON text and binary values use base64 text. The workbook follows Excel’s row and column limits, and both the query result and workbook must fit the n8n instance’s available memory. A failed query or inconsistent column list stops the export.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Save SQL table as a binary XLSX file](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Manual/0292_Manual_Stickynote_Export_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

The collection’s [MIT notice](https://github.com/Zie619/n8n-workflows/blob/94007c1445d9258a7da116646b79473e7c7c3282/LICENSE) is pinned at a later revision. This is the collection notice at that revision; it does not establish a separate original template author's license. Our changes are listed above; see [repository licensing](../../README.md#licensing).

> MIT License
>
> Copyright (c) 2025 Zie619
>
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.

The workflow reads column names separately so it can create a header-only workbook for an empty table.

</details>

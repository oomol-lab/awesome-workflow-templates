# Export a SQL Server Table to CSV

Read all rows from one SQL Server table and return a CSV file named after the schema and table.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/export-sql-server-table-to-csv.n8n.json)
<!-- template-actions:end -->

## Setup

1. Enter the schema and table names separately in **Choose the schema and table**. Use names in the configured database that can be used in a filename. The template reserves braces and semicolons.
2. Select a Microsoft SQL credential with read permission for the chosen table in **Read all rows from the table**.
3. Run the workflow manually. Download the `data` binary from **Create the CSV file** or pass it to the next node.

## Behavior

The workflow quotes the schema and table separately and runs one `SELECT *`. The file is named `schema.table.csv` and includes column headings. The native CSV writer uses commas and quotes cells that contain commas, quotes or newlines. An empty table produces no file. A failed query stops the run. The result set and CSV need to fit in the n8n instance’s memory.

<details>
<summary>Inspiration &amp; credits</summary>

Adapted from [Save SQL table as a CSV file](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Manual/0303_Manual_Stickynote_Export_Triggered.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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

</details>

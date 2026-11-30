# Daily Weather History in Airtable

Record current temperature, humidity, wind speed, location and UTC offset in Airtable each day.

<!-- template-actions:start -->
[![View in Open Flow](../../assets/view-in-openflow.svg)](https://openflow.run/templates/daily-weather-history-in-airtable/) [![n8n JSON](../../assets/n8n-json.svg)](templates/daily-weather-history-in-airtable.n8n.json)
<!-- template-actions:end -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="preview-dark.png">
  <img alt="Open Flow workflow" src="preview-light.png">
</picture>

## Setup

1. Connect OpenWeather in **Read current weather** and set the latitude and longitude in decimal degrees. The example coordinates come from the OpenWeather API documentation. Keep `units=metric` for Celsius and metres per second. [OpenWeather current weather API](https://openweathermap.org/api/current)
2. Create an Airtable table with **Location** as text and **Timezone**, **Temp**, **Humidity** and **Wind Speed** as numbers. Connect Airtable in **Save the weather record** and set the base and table IDs. Give the connection permission to create records. [Airtable create records](https://airtable.com/developers/web/api/create-records)
3. The default schedule is 10:00 UTC every day. Set the timezone in **Daily at 10:00** if the observation should follow a local clock. The original template used the instance timezone.

## Behavior

Each run fetches the current observation and appends one Airtable record. **Location** is the name returned by OpenWeather. **Timezone** is its UTC offset in seconds. **Temp** is in Celsius, **Humidity** is a percentage and **Wind Speed** is in metres per second.

A missing required observation value stops the run before Airtable. Optional minimum and maximum temperatures are unused. Check the Airtable table before replaying an uncertain write, because Airtable can create the record even if its response was lost. Each successful execution creates a new history record.

<details>
<summary>In n8n</summary>

Set `lat` and `lon` in **Read current weather** and attach a **Query Auth** credential with name `appid` and your OpenWeather API key as the value. Set the base and table in **Save the weather record** and attach an Airtable Personal Access Token credential with write access. The workflow timezone is set to UTC. Run one scheduled copy if you want one daily record.

</details>

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

Use an explicit UTC default, example coordinates and configurable destination. Verify the required observation fields before writing.

Adapted from [Automated Daily Weather Data Fetcher and Storage](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Http/1593_HTTP_Schedule_Import_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Zie619 / n8n-workflows.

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

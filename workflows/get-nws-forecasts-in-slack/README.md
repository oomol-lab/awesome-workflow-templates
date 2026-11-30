# Get National Weather Service Forecasts in Slack

Run /weather in Slack to look up a U.S. city and post its National Weather Service forecast in the conversation.

<!-- template-actions:start -->
[![n8n JSON](../../assets/n8n-json.svg)](templates/get-nws-forecasts-in-slack.n8n.json)
<!-- template-actions:end -->

## Setup

1. Create a Slack app, add a slash command named `/weather` and install the app in your workspace. In **Verify Slack and configure weather**, set `teamId` to that workspace's ID. [Slack slash command setup](https://docs.slack.dev/interactivity/implementing-slash-commands/)
2. Set `SLACK_SIGNING_SECRET` on your self-hosted n8n instance. Restrict workflow editor access when enabling access to environment variables. With an external secret store, replace both references to the environment variable in **Compute the Slack signature** with your secret expression. The workflow checks the signature against the original form body. [Slack request verification](https://docs.slack.dev/authentication/verifying-requests-from-slack/)
3. In **Verify Slack and configure weather**, set `searchUrl` to your authorized private or managed Nominatim-compatible HTTPS **Search** endpoint and set `userAgent` to an identifying application name and contact, for example `MyWeatherCommand/1.0 (weather@example.org)`. Use a geocoding deployment approved to receive the places that users type. Follow your deployment's terms and rate limits. Use a trusted endpoint that accepts the documented Search parameters. [Nominatim Search](https://nominatim.org/release-docs/latest/api/Search/) · [Public Nominatim usage policy](https://operations.osmfoundation.org/policies/nominatim/) · [NWS API requirements](https://www.weather.gov/documentation/services-web-api)
4. Activate the workflow and set the slash command's Request URL to the production URL from **Receive the Slack command**. Run `/weather Boulder, CO`. A city alone works when the search finds one matching U.S. locality.

## Behavior

n8n acknowledges the signed request before looking up the weather. It posts the place and each forecast period's name, temperature, wind and short forecast through the signed Slack response URL. Anyone in the invoking conversation can see a successful forecast. Only the person who ran the command sees lookup errors, ambiguous places and unavailable forecasts. Weather is limited to U.S. localities covered by the configured geocoder and NWS.

The workflow uses the official forecast URL returned by the NWS points service. It skips requests marked as Slack retries and makes one callback attempt per accepted execution. If Slack's callback result is uncertain, check the conversation before issuing a new command. Execution-data saving is disabled because the request contains a private response URL.

<details>
<summary>Inspiration &amp; credits</summary>

## Changes to the source

The original hard-coded Slack channel is replaced by the invoking conversation. The workflow verifies signed requests, acknowledges them before external lookups, requires an authorized Nominatim deployment and uses the forecast URL returned by the NWS API.

Adapted from [National Weather Service 7-Day Forecast in Slack](https://github.com/Zie619/n8n-workflows/blob/ae8cf6dc5b873cbb4f74587aa9180ed3a9f70682/workflows/Http/1349_HTTP_Slack_Automation_Webhook.json) in [Zie619/n8n-workflows](https://github.com/Zie619/n8n-workflows). Attribution: Alex Kim (original workflow) and Zie619 (collection). See the [original n8n gallery template](https://n8n.io/workflows/2947-national-weather-service-7-day-forecast-in-slack/).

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

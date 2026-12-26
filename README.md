# iPhones.LA

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-myleskcb-iphones-la-quotes-802ebe59/badge.svg)](https://www.tensorblock.co/mcp/servers/github-myleskcb-iphones-la-quotes-802ebe59)

Ask how much [iPhones.LA](https://iphones.la/) would pay for a used iPhone or iPad in the US. The connector gets live estimates from the shop and can check trade-in options, inventory and local coverage. Inspection confirms the final amount.

## Try a conversation

> I’m in the US. How much could I get for my iPhone 15 Pro?

The assistant can ask about storage, carrier lock and condition one question at a time. You can also give the details up front.

> Vivo en Estados Unidos. ¿Cuánto me darían por un iPhone 15 Pro de 128 GB, desbloqueado, como nuevo y sin fallas?

If the device qualifies, the shop returns an estimate in USD with a link to continue on iPhones.LA. A quote does not reserve a device or book an appointment.

[Watch the quote walkthrough](review/iphones-la-walkthrough.mp4) (1 min 43 sec). This replay shows sample requests and live results from the installed Codex plugin on December 23, 2026. Prices and inventory change.

## Connect

Add `https://iphones.la/api/mcp` as a remote MCP server using Streamable HTTP with no authentication. The endpoint is for MCP clients. Use [the web estimator](https://iphones.la/sell) for a browser quote.

### ChatGPT desktop and Codex

This is an optional, self-installed source for clients that support custom plugin marketplaces. It does not give other ChatGPT users automatic access. With a recent Codex CLI, add the source and install the plugin.

```sh
codex plugin marketplace add myleskcb/iphones-la-quotes
codex plugin add iphones-la@iphones-la-plugins
```

Restart the desktop app, check the iPhones.LA source in the Plugins directory and try a fresh conversation. Workspace policies may limit custom sources. [OpenAI’s marketplace setup guide](https://developers.openai.com/plugins/build/plugins) describes client support.

### Claude

If your account supports custom connectors, add the remote server URL above in connector settings. Choose iPhones.LA in a new conversation and allow the requested read-only calls. You can review the connected tools before using them.

### Gemini CLI

```sh
gemini extensions install https://github.com/myleskcb/iphones-la-quotes
```

Review the connection and enable the extension. To remove it, run `gemini extensions uninstall iphones-la`.

### Google Antigravity

The [Antigravity plugin](antigravity/) connects to the same endpoint. To validate the plugin from a copy of this repository, run `agy plugin validate --strict ./antigravity`.

## What the five tools do

| Tool | What you can ask |
| --- | --- |
| `get_cash_offer` | What would you pay for my used iPhone or iPad? |
| `list_devices_we_buy` | Which iPhone 15 models can I sell? |
| `check_service_area` | Can I meet locally or mail my phone from ZIP 90802? |
| `trade_in_quote` | What would I owe if I applied my phone’s value to a replacement? |
| `search_shop` | Which iPhones are in stock under $600? |

## Privacy and availability

Only tool arguments are needed. Share device details, your country and the language you prefer. A US ZIP code is useful for local coverage. Keep serial numbers, IMEIs, passwords, verification codes, street addresses and payment details out of chat.

The tools are read-only. The connector has no local executable, no API key and no checkout permissions. US buybacks, trade-ins and retail only. International wholesale buyers may [ask about stock](https://iphones.la/Contact?topic=stock) with destination country, quantities, models, storage, grades and carrier restrictions. The shop confirms pricing and shipping separately.

[Privacy](https://iphones.la/privacy) · [Terms](https://iphones.la/terms) · [Support](https://iphones.la/Contact) · [Agent reference](https://iphones.la/llms.txt)

# URLMatcher connectors

Investigate site migrations with the crawl evidence and redirect mappings in your [URLMatcher](https://urlmatcher.com/) account. Both connectors use the hosted HTTPS endpoint and the permissions of the person who signs in.

## Claude

**Claude on the web or desktop.** Open **Settings → Connectors → Add custom connector**, name it **URLMatcher**, and paste the following server URL. Select **Connect** and sign in to URLMatcher.

```text
https://api.urlmatcher.com/functions/v1/mcp
```

**Claude Code.** Run these commands in Claude Code. For a local checkout, substitute the absolute repository path in the first command.

```text
/plugin marketplace add URLMatcher/urlmatcher-connectors
/plugin install urlmatcher@urlmatcher-connectors
/reload-plugins
/mcp
```

In the MCP menu, select URLMatcher and authenticate. The plugin includes a migration review workflow. For a connection without the plugin, run `claude mcp add --transport http urlmatcher https://api.urlmatcher.com/functions/v1/mcp` and authenticate from `/mcp`.

For directory review, use **URLMatcher** as the connector name, the server URL above and the examples under **Try it**. It supports OAuth discovery and dynamic client registration. [Claude connector submission](https://claude.com/docs/connectors/building/submission) · [Privacy](https://urlmatcher.com/privacy) · [Support](https://urlmatcher.com/contact)

## Microsoft Copilot

Use the [Copilot Studio connector and Microsoft 365 packaging guide](microsoft/README.md) to add URLMatcher to a test agent or package it with your tenant's OAuth registration.

## ChatGPT

[Open URLMatcher in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6ad93868a6088191aa778f2ae9d099ef), connect the URLMatcher account that owns your projects and select a site. See [URLMatcher for ChatGPT](https://urlmatcher.com/features/ai-integrations) for examples covering crawls, migrations, redirects and Search Console.

## Try it

- “List my URLMatcher projects and show the latest completed crawl for my site.”
- “Which URLs have technical blockers in my latest migration check? Include the before and after evidence.”
- “Show my latest crawl's 404 URLs and the date they were measured.”

Start with a project you own. A crawl or migration question needs the corresponding saved measurement in URLMatcher. Google Search Console questions require a connected property. Starting new crawls or analyses can use account allowances. The Microsoft 365 package includes eight tools for inspecting saved evidence.

[Open URLMatcher](https://app.urlmatcher.com) · [URL mapping](https://urlmatcher.com/features/url-mapping) · [Free redirect checker](https://urlmatcher.com/tools/redirect-checker) · [Pricing](https://urlmatcher.com/pricing) · [Support](https://urlmatcher.com/contact) · [Privacy](https://urlmatcher.com/privacy) · [Terms](https://urlmatcher.com/terms)

# Dignite SEO

A plugin that assesses a website and guides the work on its SEO. It is a set of skills over one connector: the
measuring and the judging are done by Dignite's server, and the skills hold the order in which the work goes.

## Install

In Claude Code:

```
/plugin install dignite-seo --marketplace dignite-projects/dignite-seo
```

On older versions, add the marketplace first, then install:

```
/plugin marketplace add dignite-projects/dignite-seo
/plugin install dignite-seo@dignite
```

Then sign in with a Dignite account when the connector asks, and say, for example, "Assess https://example.com and tell me what to fix first."

## What it does

| Skill | Use it when |
|---|---|
| `seo` | The front door: picks which of the two jobs below fits what was asked. |
| `seo-assess` | The site is to be assessed as a whole. The server crawls it and returns two scores, the problems found with their evidence, and an improvement plan in the order to do it. |
| `seo-answer` | There is an SEO question, or a change to check before it is made. The answer comes from a rule library in which every rule has an evidence grade and a source; where the library has nothing, the answer says so. |

## The connector

The skills use the tools of one remote MCP server, `https://api.dignite.com/seo-mcp`, which this plugin
declares. It needs a sign-in with a Dignite account. Without the connector the skills stop: they do not fall
back on general SEO knowledge.

- The server reads the public website it is asked about, obeying its robots.txt. It asks no search engine, no
  map service and no AI model.
- It says what to change and why, and never changes the website. The change is made with the user's own
  tools - the site's CMS, or a connector that writes to it - or by the user. Once it is made, the server
  reads the live page to check it.
- An assessment can be read only by the account that started it. A copy of each result's record is returned to
  the assistant, which writes it to a folder on the user's machine or, where it cannot write files, hands it to
  the user to keep.

## What it does not do

It does not change websites, build or redesign them, buy or run advertising, or supply paid keyword, backlink or
AI-visibility data. It makes no promise of traffic, rankings, or what an AI assistant will answer.

## Links

- About Dignite SEO: https://dignite.com/website-ai-seo/ai-plugin
- Support: https://dignite.com/contact
- Privacy policy: https://dignite.com/privacy-policy
- Terms of service: https://dignite.com/terms-of-service

## License

The skills and manifests in this folder are under the MIT License (see `LICENSE`). The service behind the
connector is Dignite's, under its terms of service.

# Automium

An early-stage platform for website testing driven by AI agents. The design: an
agent works from a compact description of the page instead of screenshots, its
actions are compiled to repeatable steps, and every run can be replayed.

## Status: not usable for testing websites yet

The contracts and in-memory logic are written and tested, but nothing connects
them to a real browser, database or queue.

| Part | State |
| --- | --- |
| Journey compiler, planner contract, executor, replay and assertion logic | Works in memory |
| Page snapshot enrichment, change detection, screenshot budgeting | Works on data you supply |
| MCP server: list apps and fixtures, compile journeys, compare planners | Uses built-in fixture data |
| Sample apps used as test targets: Altitude, Switchboard, Foundry | Domain logic only |
| Browser runtime | **Stub.** Reports success without opening a page |
| Postgres, Redis, BullMQ and WorkOS adapters | **Stubs** |
| Worker process | **Stub.** Start and stop do nothing |
| AI provider adapters, HTTP API, command-line tool | Not started |

A successful result from the browser runtime therefore proves nothing about a
website.

## Develop

Needs Node.js 20 or newer and pnpm.

```bash
pnpm install
pnpm test:run
```

The packages are private and are not published to npm.

- `packages/` holds the platform, one folder per concern.
- `apps/` holds the sample apps and the operator consoles.
- `specs/` holds the designs.

## What a working browser runtime needs

1. Add Playwright and implement the `BrowserRuntime` interface in
   `packages/browser-runtime`: navigate, read the accessibility tree, act on an
   element, capture a screenshot, and report network, console and page changes.
2. Map each enriched element ID back to a live element, so an action reaches the
   element the agent chose.
3. Have the worker process take a run, drive the runtime and store the steps.
4. Implement one AI provider adapter and at least one real storage adapter.
5. Test the whole path against one of the sample apps served over HTTP.

[tasks/roadmap.md](tasks/roadmap.md) has the full plan.

# Shield Studio

Dashboard for configuring and managing AI gateway providers, guardrails,
projects, and policies.

## Development

Built with [Deno Fresh 2](https://fresh.deno.dev/) and
[Preact](https://preactjs.com/).

```sh
deno task dev
```

## Structure

```
├── deno.json              Workspace root
├── routes/                Fresh routes
├── islands/               Interactive Preact islands
├── components/            Shared components
├── providers/             Model provider configuration
├── guardrails/            Security and compliance guardrails
├── projects/              Project workspaces and budgets
├── team/                  Members and roles
├── policies/              Organisational governance rules
├── keys/                  API credential management
└── static/                Static assets
```

## Governance

Governed by the [Omnifi Foundation](https://omnifi.coop).
[Responsible Engineering Ab](https://responsible.engineering) is a contributing
organisation.

## License

LGPL-3.0-or-later — see LICENSE.txt for details.

# Icons of the org profile

The tiles and icons of the org profile (`profile/README.md`):

| Folder          | Used in                                            | Size             |
|-----------------|----------------------------------------------------|------------------|
| `links/`        | the website, docs, blog and agent.security links   | 206 × 128        |
| `projects/`     | "Build and contribute"                             | 48 × 48          |
| `sdk/`          | "Our SDKs"                                         | 116 × 104        |
| `integrations/` | "Integrations"                                     | 116 × 104        |
| `examples/`     | the three applications in "Examples and demos"     | 64 × 64          |

Each icon has a light and a dark file; the README switches between them with `<picture>` and
`prefers-color-scheme`.

The README uses full `https://raw.githubusercontent.com/permitio/.github/main/…` addresses for them.
GitHub turns relative paths into full addresses only on its website: apps that read the README
through the API, such as GitHub Mobile, get the relative path.

The tiles use GitHub's colors: card `#f6f8fa` / `#151b23`, border `#d1d9e0` / `#3d444d`, logo and
label `#1f2328` / `#f0f6fc` (light / dark). Permit.io's own links and projects have a gradient
from `#ef6c1a` to `#a63fd1` in light mode and from `#ffb171` to `#df90ec` in dark mode.

## Logos

The logos come from [Simple Icons](https://simpleicons.org/) 16.40.0, except FastMCP's.

| Logo      | Simple Icons slug | Mark's license                                                         |
|-----------|-------------------|------------------------------------------------------------------------|
| Python    | `python`          | CC0-1.0 (Simple Icons)                                                 |
| Node.js   | `nodedotjs`       | CC0-1.0 (Simple Icons)                                                 |
| Go        | `go`              | CC0-1.0 (Simple Icons)                                                 |
| Java      | `openjdk`         | BSD-3-Clause: Duke, from the OpenJDK project                           |
| Kotlin    | `kotlin`          | CC0-1.0 (Simple Icons)                                                 |
| .NET      | `dotnet`          | CC0-1.0: from the .NET Foundation's brand repository                   |
| Ruby      | `ruby`            | CC BY-SA 2.5: the Ruby logo, © 2006 Yukihiro Matsumoto                 |
| PHP       | `php`             | CC BY-SA 4.0: the PHP logo, © Colin Viebrock                           |
| Erlang    | `erlang`          | CC0-1.0 (Simple Icons)                                                 |
| C++       | `cplusplus`       | CC0-1.0 (Simple Icons)                                                 |
| Terraform | `terraform`       | CC0-1.0 (Simple Icons)                                                 |
| FastMCP   | none              | Apache-2.0: from the [FastMCP](https://github.com/PrefectHQ/fastmcp) repository |
| LangChain | `langchain`       | CC0-1.0 (Simple Icons)                                                 |
| Langflow  | `langflow`        | CC0-1.0 (Simple Icons)                                                 |
| n8n       | `n8n`             | CC0-1.0 (Simple Icons)                                                 |
| Prisma    | `prisma`          | CC0-1.0 (Simple Icons)                                                 |
| Strapi    | `strapi`          | CC0-1.0 (Simple Icons)                                                 |
| Next.js   | `nextdotjs`       | CC0-1.0 (Simple Icons)                                                 |

`ruby-light.svg` and `ruby-dark.svg` recolor the Ruby logo and are shared under CC BY-SA 2.5 too.
`php-light.svg` and `php-dark.svg` recolor the PHP logo and are shared under CC BY-SA 4.0 too.

The trademarks belong to their owners and are used here only to name the language or tool each
SDK, integration or example is for.

## Other icons

All other icons are [Octicons](https://github.com/primer/octicons) 19.44.0, © GitHub Inc., under
the [MIT license](https://github.com/primer/octicons/blob/main/LICENSE).

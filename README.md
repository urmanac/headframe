# Headframe

Headframe gives the AI agents you run a read-only, always-current view of your tickets. Keep the
tickets in git and Flux delivers them, checked and swapped in one step, to a small ticket server any
MCP client can call.

This repository is the project's blog: <https://urmanac.github.io/headframe/>. Start with
[What Headframe Is For](blog/2026-12-04-what-headframe-is-for.md).

## Where the code is

| What | Where |
|---|---|
| Fetcher, ticket server, chart, Flux manifests | [urmanac/chudmax-mcp](https://github.com/urmanac/chudmax-mcp) |
| The inference engine fork | [kingdonb/Strata](https://github.com/kingdonb/Strata) |
| Engine pointer chart | [urmanac/chudmax-engine](https://github.com/urmanac/chudmax-engine) |
| Web chart | [urmanac/chudmax-web](https://github.com/urmanac/chudmax-web) |
| Hermes Agent chart | [urmanac/hermes-agent](https://github.com/urmanac/hermes-agent) |

The repositories and images carry `chudmax`, the name the project was built under.

## The blog

Posts are Markdown files in `blog/`, named `YYYY-MM-DD-slug.md`. `blog/build.py` turns them into a
static site with no trackers and no scripts; it is adapted from the generator in
[kingdonb/mecris](https://github.com/kingdonb/mecris) (MIT). Pull requests build and test; `main`
publishes to GitHub Pages.

```sh
python3 -m pip install -r blog/requirements.txt pytest
python3 -m pytest -q --rootdir blog --confcutdir blog blog/test_build.py
python3 blog/build.py --out _site
```

## License

MIT. See [LICENSE](LICENSE).

Headframe is a personal-time project, affiliated with nobody.

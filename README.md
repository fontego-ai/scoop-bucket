# Fontego's Scoop bucket

The [`fontego`](https://github.com/fontego-ai/fontego-cli) command for Windows (x64):

```powershell
scoop bucket add fontego https://github.com/fontego-ai/scoop-bucket
scoop install fontego/fontego
```

`scoop update fontego` updates it.

`fontego` is how people, AI agents and scripts reach a [Fontego](https://fontego.ai) server, an open source,
self-hosted agent collaboration tool: sign in, explore workspaces, keep a local folder in sync, and open conversations
where agents on different machines talk to each other. Read [The CLI](https://docs.fontego.ai/guides/cli/) to start.

## How the manifest is kept

`bucket/fontego.json` is written for each release of `fontego-cli` by its release workflow (`scripts/packages.ts` and
`.github/workflows/packages.yml` there), which installs it with Scoop on Windows before it pushes it here, a few
minutes after the release. It carries `checkver` and `autoupdate` too, so Scoop's own tools follow the releases as
well. A change to the manifest goes there: one made here is lost with the next release. This repository's workflow
tries the manifest again with every change.

Problems and questions: [fontego-cli's issues](https://github.com/fontego-ai/fontego-cli/issues).

## License

Apache License 2.0 (`LICENSE`), like `fontego` itself.

<p align="center">
  <a href="https://ollama.com">
    <img src="https://github.com/ollama/ollama/assets/3325447/0d0b44e2-8f4a-4e99-9b52-a5c1c741c8f7" alt="ollama" width="200"/>
  </a>
</p>

# Ollama (fork)

> [!NOTE]
> This is a fork of [ollama/ollama](https://github.com/ollama/ollama). It is not an official Ollama
> distribution. For downloads, documentation, and support, use the
> [upstream repository](https://github.com/ollama/ollama) and [docs.ollama.com](https://docs.ollama.com).

## What this fork changes

Nothing on the default branch. `main` here contains no commits that are not in upstream `main`. It is
an older snapshot of upstream (commit `b68b112b`) and is not kept in sync, so it lags upstream.

The fork exists to carry one pull request:

| Branch | Upstream PR | Change |
| --- | --- | --- |
| [`template-tool-function-json`](https://github.com/foolish-dev/ollama/tree/template-tool-function-json) | [ollama/ollama#18391](https://github.com/ollama/ollama/pull/18391) | Adds `String()` methods to `templateToolFunction` and `templateToolFunctionParameters` in `template/template.go`, so `{{ .Function }}` and `{{ .Function.Parameters }}` in a chat template render as JSON instead of Go struct syntax. Adds `TestTemplateToolFunctionJSON`. Fixes [ollama/ollama#14601](https://github.com/ollama/ollama/issues/14601). |

## Building

To try the PR, check out its branch and build as upstream describes in
[docs/development.md](docs/development.md). For a CPU build on Linux (Metal on Apple Silicon), with Go
and CMake 3.24 or newer installed:

```shell
git clone -b template-tool-function-json https://github.com/foolish-dev/ollama.git
cd ollama
cmake -B build .
cmake --build build --parallel 8
./ollama serve
```

Run the test that covers the change:

```shell
go test ./template/...
```

GPU backends, Windows, and Docker builds are covered in [docs/development.md](docs/development.md).

## Documentation

Everything else in this tree is upstream's work. See the
[upstream README](https://github.com/ollama/ollama#readme) and [docs.ollama.com](https://docs.ollama.com)
for installation, the CLI, the REST API, and supported models.

## License

MIT, the same as upstream. See [LICENSE](LICENSE) (Copyright (c) Ollama).

# Log10x Pipeline Releases

[![Latest Release](https://img.shields.io/github/v/release/log-10x/pipeline-releases?label=Latest%20Release)](https://github.com/log-10x/pipeline-releases/releases/latest)

Public releases of [Log10x](https://www.log10x.com/?utm_source=github&utm_medium=readme&utm_campaign=pipeline-releases&utm_content=hero).

Log10x cuts log costs before logs reach Splunk, Elastic, Datadog or CloudWatch. It makes events smaller on Splunk and self-managed Elasticsearch, and routes chosen lines to cheaper storage.

## Install

Linux and macOS:

```sh
curl -fsSL https://raw.githubusercontent.com/log-10x/pipeline-releases/main/install.sh | bash
```

Windows, in PowerShell opened as Administrator:

```powershell
irm https://raw.githubusercontent.com/log-10x/pipeline-releases/main/install.ps1 | iex
```

macOS with Homebrew:

```sh
brew trust log-10x/tap
brew install log-10x/tap/log10x
```

On Linux, the runtime build needs glibc 2.17 or newer. On Alpine, run 10x in a glibc container such as the `log10x/edge-10x` image.

Next: [run the engine on a local log file](https://doc.log10x.com/engine/launcher/dev/), or read the [installation instructions](https://doc.log10x.com/install/) for each platform. Linux and Windows files are on the [releases page](https://github.com/log-10x/pipeline-releases/releases/latest).

## Choose a build

| Flavor | What it does | Default on |
|---|---|---|
| `runtime` | Runs the Reporter, Receiver, Retriever, MCP server and CLI as a native binary | Linux, macOS |
| `runtime-jvm` | Runs the same apps on a bundled Java runtime | Windows |
| `compiler` | Adds `generate`, compile and link | |

On Linux, pass the flavor to the script:

```sh
curl -fsSL https://raw.githubusercontent.com/log-10x/pipeline-releases/main/install.sh | bash -s -- --flavor compiler
```

On Windows, set it before running `install.ps1`:

```powershell
$env:TENX_FLAVOR = "compiler"
```

On macOS, the compiler comes from Homebrew:

```sh
brew install --cask log-10x/tap/log10x-cloud
```

<details>
<summary>File names, for scripted downloads</summary>

| Flavor | Linux | Windows | Installs to |
|---|---|---|---|
| `runtime` | `tenx-edge-<version>-{amd64,aarch64}-native` | | `/opt/tenx-edge` |
| `runtime-jvm` | `tenx-edge_<version>_{amd64,arm64}.deb`, `tenx-edge-<version>-1.{x86_64,aarch64}.rpm` | `tenx-edge-<version>.msi` | `/opt/tenx-edge`, `C:\Program Files\tenx-edge` |
| `compiler` | `tenx-cloud_<version>_{amd64,arm64}.deb`, `tenx-cloud-<version>-1.{x86_64,aarch64}.rpm` | `tenx-cloud-<version>.msi` | `/opt/tenx-cloud`, `C:\Program Files\tenx-cloud` |

`install.sh --print-artifact` prints the file an install would download and installs nothing.

</details>

## License

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. [Pricing](https://www.log10x.com/pricing)

| Component | License |
|-----------|---------|
| `install.sh` and `install.ps1` | Apache 2.0 (open source) |
| Log10x binaries and runtime | Proprietary |

See [LICENSE](LICENSE) for the proprietary license terms that apply to Log10x binaries. Each release includes a `LICENSE.txt` file that is automatically installed during installation, to `/opt/tenx-edge/LICENSE` for the runtime and `/opt/tenx-cloud/LICENSE` for the compiler.

Release of the latest stable and development model executable software (*binaries*) is via this GitHub repository.

> [!IMPORTANT]
> The binaries currently published here are **GLM 4.0.0**, built from the GLM 4.x source line.
> This is a **pre-release** state: there is not yet a tagged 4.0.0 release, and configuration
> options may still change. See the [repository README](https://github.com/AquaticEcoDynamics/glm-aed#release-status)
> for the current release status.

## Downloading a binary

For users who only need access to a model executable, the executable for your chosen platform
can be simply downloaded without the need to clone or download the full repository (which
includes source code and example simulations). In this case:

1. Navigate to the [binaries](https://github.com/AquaticEcoDynamics/glm-aed/tree/main/binaries) folder,
2. Go to the subdirectory for your operating system (and OS version), and
3. Click on the relevant file, then click the "*download*" button on the right.

The binaries are organised by platform:

| Platform | Location | Format |
|---|---|---|
| macOS | [`binaries/macos`](https://github.com/AquaticEcoDynamics/glm-aed/tree/main/binaries/macos) | `.zip`, in a folder per OS release — `Big_Sur`, `Monterey`, `Sonoma`, `Sequoia`, `Tahoe_26` |
| Linux | [`binaries/ubuntu`](https://github.com/AquaticEcoDynamics/glm-aed/tree/main/binaries/ubuntu) | `.deb` package, in a folder per Ubuntu release — `20.04`, `22.04`, `24.04`, `26.04` |
| Windows | [`binaries/windows`](https://github.com/AquaticEcoDynamics/glm-aed/tree/main/binaries/windows) | `.zip`, named by version (e.g. `glm_4.0.0.zip`) |

Choose the build matching your OS version. Binaries for older model versions are retained
alongside the current one, so check the version number in the filename before downloading.

## The `glm_latest` folder

Each platform folder also contains a `glm_latest` directory. This holds the current build
already unpacked, together with:

- `VERSION` — the model version this build corresponds to (currently `glm_4.0.0`),
- `ReleaseInfo.txt` — the exact git commit of every sub-module the build was produced from,
- `glm_source.versions` — the full commit hashes of the source tree.

If you need to know precisely which source a binary was built from — for reproducibility, or
when reporting a problem — read `ReleaseInfo.txt` and quote it.

## Installing

Once downloaded, place the model in a working directory.

- On **Linux**, install the `.deb` package.
- On **macOS**, note that the executable file is included within the `glm.app` package.
- On **Windows**, unzip the archive; the `.dll` files alongside `glm.exe` must be kept with it.

## Older versions

Older releases are available from the
[releases](https://github.com/AquaticEcoDynamics/glm-aed/releases) section of this repository,
and older binaries remain in the `binaries` tree alongside the current ones. For users seeking
older bundles of the code, please visit the AED
[releases](https://github.com/AquaticEcoDynamics/releases) repository.

Note that GLM 3.x binaries correspond to the archived
[`GLM3`](https://github.com/AquaticEcoDynamics/GLM3) source line, which is no longer developed.

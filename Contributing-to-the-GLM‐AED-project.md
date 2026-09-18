# Contributing to GLM-AED project

This workflow lets you develop against an AquaticEcoDynamics (AED) repository
(e.g. [GLM](https://github.com/AquaticEcoDynamics/GLM)) while using
[AED_Tools](https://github.com/AquaticEcoDynamics/AED_Tools) to manage the sibling
dependency libraries (`libaed-water`, `libaed-benthic`, `libplot`, `libutil`, etc.) that
the build scripts expect to find next to it. It assumes you're comfortable with git and
the command line.

Developing in a private repository allows you keep your development progress private until 
you are ready to contribute back.  Developing in public repository allows your development 
progress to be publically viewable.  

## AED_Tools Structure

`AED_Tools` is itself a GitHub repository, but it's not one you fork or modify as part
of this workflow — you clone it once (step 2) and leave it alone from then on. It holds:

- **Scripts** to fetch and build AED source code: `fetch_sources.sh`, `build_glm.sh`,
  `clean.sh`, and equivalents for the other AED projects it supports.
- **The source directories those scripts fetch.** After running `./fetch_sources.sh glm`
  (step 3), `AED_Tools/` will contain sibling directories like `GLM/`, `libaed-water/`,
  `libaed-benthic/`, `libaed-demo/`, `libplot/`, and `libutil/`.

A **library** here is one of those `lib*`-prefixed directories (`libaed-water`,
`libaed-benthic`, `libaed-demo`, `libplot`, `libutil`, ...) — a package of Fortran/C
source code that doesn't run on its own, but gets compiled and linked into a model like
GLM at build time. `libaed-water`, for example, provides the water-quality/biogeochemical
process code that GLM calls into; `libplot` and `libutil` provide plotting and utility
routines used across several AED projects. This is different from `GLM` itself, which is
the **model** — the driver program that produces the runnable `glm` executable. Both
"libraries" and "models" are ordinary GitHub repositories under `AquaticEcoDynamics/`,
and everything in this guide (private mirror vs. fork, steps 1/4/5/9/10, etc.) applies
the same way whichever kind you're modifying.

Each of those fetched directories is its own separate GitHub repository (e.g.
`AquaticEcoDynamics/GLM`, `AquaticEcoDynamics/libaed-water`) — this is where your actual
code changes happen:

- **Not modifying a given library or model?** Leave it exactly as `fetch_sources.sh` cloned it,
  and let AED_Tools keep it current for you — re-running `./fetch_sources.sh glm` later
  just `git pull`s it in place.
- **Modifying a library or model?** Follow steps 1, 4, 5, 9, and 10 below to swap that one
  directory out for your own working copy (private mirror or fork), leaving every other
  directory AED_Tools fetched untouched.

The example below uses `GLM` as the target repo — substitute any other AED_Tools-managed
repo (`libaed-api`, `libaed-water`, ...) where noted.

> **Note:** GitHub doesn't allow forks to be made private ("For security reasons, you
> cannot change the visibility of a fork."). So a private working copy isn't a real
> GitHub fork — it's a **mirror** — and mirrors aren't part of GitHub's fork network,
> which is what pull requests require. Steps 1, 5, 9, and 10 below are split into
> **Private repo** / **Public repo** subsections wherever that distinction changes what
> you do; steps with no split are the same either way.

## Prerequisites

- A GitHub account with your credentials set up on your computer (see below).
- `git`, plus a Fortran/C toolchain for building GLM (`gfortran`/`gcc` by default;
  `build_glm.sh` also supports `--ifort`, `--ifx`, `--clang`, `--flang`).

### Setting up GitHub credentials

Cloning/pushing private repositories over `git@github.com:...` URLs (used throughout
this guide) requires an SSH key registered with your account:

```sh
ssh-keygen -t ed25519 -C "<your-email>"   # press enter to accept defaults; set a passphrase or leave blank
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub                  # copy this output
```

Then in your browser, go to **github.com → Settings → SSH and GPG keys → New SSH key**,
paste the copied key, and save. Verify it worked with:

```sh
ssh -T git@github.com
```

(If you'd rather not manage an SSH key, you can use `https://github.com/...` URLs
instead and authenticate with a [Personal Access Token](https://github.com/settings/tokens)
in place of a password — just swap any `git@github.com:` URL below for the equivalent
`https://github.com/` one.)

## Steps

### 1. Create your working copy

#### Private repo

GitHub can't make a fork private, so instead create a private **mirror**: a standalone
copy, not a GitHub fork.

In your browser, create a new **empty, private** repository at github.com — name it
something distinct from the original, e.g. `GLM-dev`, and don't check any of the
"initialize with README/.gitignore/license" options (the mirror push below needs it
empty). You'll use this repo for your day-to-day private work.

Then, locally, mirror the public repo's full history into it:

```sh
git clone --bare https://github.com/AquaticEcoDynamics/GLM.git GLM-mirror-tmp
cd GLM-mirror-tmp
git push --mirror git@github.com:<your-username>/GLM-dev.git
cd ..
rm -rf GLM-mirror-tmp
```

Because `GLM-dev` isn't a real fork, you'll need a second, ordinary fork later just to
open a pull request — see step 9.

#### Public repo

In your browser, go to https://github.com/AquaticEcoDynamics/GLM and click **Fork**.
This creates `github.com/<your-username>/GLM` and, being a real fork, is already part of
GitHub's fork network — so step 9 won't be needed later.

### 2. Clone AED_Tools

Open a terminal and navigate to wherever you keep your code (e.g. `~/Documents/Code`),
then clone AED_Tools into it:

```sh
cd ~/Documents/Code            # replace with wherever you want this to live
git clone git@github.com:AquaticEcoDynamics/AED_Tools.git
cd AED_Tools
```

(AED-internal contributors use `AED_Tools_Private` instead, which adds support for the
"plus" AED libraries.)

### 3. Fetch sources for GLM

```sh
./fetch_sources.sh glm
```

This clones the **official** `GLM` repo plus its dependencies (`libaed-water`,
`libaed-benthic`, `libaed-demo`, `libplot`, `libutil`) as sibling directories under
`AED_Tools/`. These are all public repos, so no GitHub credentials are needed for this
step.

### 4. Delete the repo(s) you're replacing

```sh
rm -rf GLM
```

Only remove directories corresponding to repos you made a working copy of in step 1.
Leave the official dependency libraries in place unless you're also contributing to
them.

### 5. Clone your working copy into AED_Tools

#### Private repo

```sh
git clone git@github.com:<your-username>/GLM-dev.git GLM
cd GLM
git remote add upstream git@github.com:AquaticEcoDynamics/GLM.git
git fetch upstream
cd ..
```

The local directory must be named exactly `GLM` — the build scripts assume this
layout — even though the GitHub repo behind it is named `GLM-dev`.

#### Public repo

```sh
git clone git@github.com:<your-username>/GLM.git GLM
cd GLM
git remote add upstream git@github.com:AquaticEcoDynamics/GLM.git
git fetch upstream
cd ..
```

### 6. Build and test

Run the build from the **AED_Tools root**, using the project's build scripts — not
`make` inside `GLM/` directly:

```sh
./clean.sh
./build_glm.sh --no-gui
```

(`--no-gui` skips the plotting/GUI dependencies; drop it if you have those installed.)

To test the build, fetch an example simulation and run the binary against it:

```sh
./fetch_sources.sh examples      # one-time: pulls GLM_Examples
cd GLM_Examples/<example-of-choice>
../../GLM/glm/glm
```

### 7. Commit your changes

```sh
cd GLM
git checkout -b <feature-branch-name>
# make your edits
git add <files>
git commit -m "<message>"
```

Before opening a PR, it's good practice to sync with upstream first:

```sh
git fetch upstream
git rebase upstream/<default-branch>   # check the default branch with: git remote show upstream
```

### 8. Push your branch

```sh
git push -u origin <feature-branch-name>
```

This command is the same either way, but what it accomplishes differs: with a **public**
repo, `origin` is already a fork in GitHub's network, so this already puts your branch
somewhere you can open a PR from (skip step 9). With a **private** repo, this only backs
your work up to `GLM-dev` — continue to step 9 before you can open a PR.

### 9. Fork the repo to prepare for a pull request

> **Public repo? Skip this step** — your fork is already part of GitHub's network from
> step 1, so step 8's push already put your branch somewhere you can PR from.

GitHub only allows pull requests between repos in the same fork network, and `GLM-dev`
isn't part of it. So when a branch is ready to contribute back, create an ordinary fork
just for that purpose:

a. In your browser, go to https://github.com/AquaticEcoDynamics/GLM and click **Fork**.
   This creates `github.com/<your-username>/GLM` — a normal, public fork (forks can't be
   made private, so only push the specific branch you're contributing, not your whole
   private history from `GLM-dev`).

b. Add it as a second remote in your local `GLM` directory and push just that branch:

```sh
cd GLM
git remote add contrib git@github.com:<your-username>/GLM.git
git push contrib <feature-branch-name>
cd ..
```

### 10. Open a pull request to the upstream repo

#### Private repo

In your browser, go to `github.com/<your-username>/GLM` (the public fork created in step
9), switch to your branch, and click **Contribute → Open pull request**.

#### Public repo

In your browser, go to `github.com/<your-username>/GLM` (your fork from step 1), switch
to your branch, and click **Contribute → Open pull request**.

#### Either way

GitHub will automatically target the pull request at the upstream
`AquaticEcoDynamics/GLM` repo — confirm that on the compare page before submitting, then
add a title/description and click **Create pull request**.

## Notes

- Repeating `./fetch_sources.sh glm` later will `git pull` inside `GLM/` (pointed at your
  working copy as `origin`), so it won't automatically bring in new upstream commits —
  use `git fetch upstream` + rebase/merge for that.
- With a private repo, the public fork from step 9 is just a conduit for pull
  requests — keep doing your actual work against `GLM-dev`/`origin`, and only push
  branches to `contrib` when they're ready to submit.
- This same pattern applies to any AED_Tools-managed repo, not just GLM.

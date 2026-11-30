# AGENTS.md

Notes for AI agents working in this repository.

## Language

- Everything in the repository is written in **English**: code, identifiers, comments, commit messages, documentation
  and UI texts. This is an open source project that other people are meant to contribute to.
- Only the conversation with the maintainer (prompts and answers while working) is in German.
- UI texts are localized: English is the neutral language (`src/MediaRenamer/Resources/Strings.resx`), translations are
  `Strings.<culture>.resx` next to it (currently `de`). Translations are the only place where non-English text belongs.
  Never hard-code UI texts; add a key to all resx files and a property to `Resources/Strings.cs`, then use it in XAML
  via `{x:Static res:Strings.Key}` or in code via `Strings.Key`.

## Project

- Cross-platform desktop application (Windows, Linux, macOS) that renames TV show video files based on TheMovieDB.
- **Requirements: `docs/requirements.md`.** It is the reference for behavior and tests; requirement IDs (e.g. `D-5`)
  may be referenced in code and tests. Keep it up to date when behavior changes, including the open questions and
  the implementation status at the end.
- Stack: C# / .NET 10 (LTS, built with the .NET 11 SDK) with [Avalonia UI](https://avaloniaui.net/). The deliverable
  is a standalone executable (self-contained, single file), no runtime installation required for the user. The executables are intentionally
  not code-signed (decided, see `docs/requirements.md` section 9); do not add code signing.
- The SDK version is pinned in `global.json`; CI uses the same version. Avalonia's source generators need a
  recent compiler, so an older SDK fails with errors like `InitializeComponent does not exist`.
- Solution `MediaRenamer.sln` with these projects:
  - `src/MediaRenamer.Core`: business logic without UI dependency (folder and season detection, episode number
    recognition, naming, title cleaning, duplicate check, renaming). New business logic belongs here, with tests.
  - `src/MediaRenamer`: the Avalonia desktop application. `ViewModels/` contains the complete UI logic (MVVM with
    CommunityToolkit.Mvvm) and must not use Avalonia types, so it can be tested without a display; `Views/` contains
    the XAML views (compiled bindings, `x:DataType` required).
  - `tests/MediaRenamer.Core.Tests`: xUnit v3 tests of the core library; file system tests use `TempFolder`.
  - `tests/MediaRenamer.Tests`: tests of the view models, plus `ScreenshotTests`.
- Common settings are in `Directory.Build.props`, all package versions in `Directory.Packages.props`
  (central package management: `PackageReference` without `Version`).
- Build: `dotnet build`. Test: `dotnet test` (runs on Microsoft.Testing.Platform, configured in `global.json`).
  Run: `dotnet run --project src/MediaRenamer -- <folder> [<folder> ...]`.
- Release build, e.g. Windows: `dotnet publish src/MediaRenamer -c Release -r win-x64 --self-contained -p:PublishSingleFile=true`
  (other runtime IDs: `linux-x64`, `osx-x64`, `osx-arm64`).
- Publishing trims and compresses the executable (`PublishTrimmed`, `EnableCompressionInSingleFile` in the csproj).
  Trim warnings are errors: fix them (e.g. avoid reflection, use compiled bindings), never suppress them blindly.
- The result of publishing is exactly one file on every platform. Debug symbols of native libraries shipped by
  packages are removed from the publish output (target `RemovePackageDebugSymbolsFromPublish` in the csproj).
  A macOS `.app` bundle is not implemented yet.
- CI: `.github/workflows/build.yml` ("Build & Release") publishes the executable for `win-x64`, `linux-x64`,
  `osx-arm64` and `osx-x64`, and runs the tests on Windows, Linux and macOS. Pull requests are only built
  (artifacts); pushes to `main` additionally create a tag and a public GitHub release with the next version number (changes only to `*.md`, `LICENSE`, `.idea/` or `.github/`
  don't create a release; use "Run workflow" to release manually).
- Self-update (requirements section 10): `MediaRenamer.Core/Updates/UpdateService.cs` downloads the release file
  `MediaRenamer-<runtime>.zip`/`.tar.gz` and expects the executable at the top level of the archive. Keep the asset
  names and the archive layout in `.github/workflows/build.yml` compatible, otherwise installed versions can no
  longer update themselves. Never modify or rename the running executable: a single-file app loads assemblies lazily
  from its own file (doing so made the restart of 1.0.1 to 1.0.3 fail with `FileNotFoundException` for
  `System.Diagnostics.Process`). The downloaded `<name>.new` completes the update (`--complete-update=`, see
  `UpdateArguments` and `Program.Main`); keep these options supported in all future versions.
- Dependabot (`.github/dependabot.yml`) combines all .NET SDK, NuGet and GitHub Actions updates into one weekly pull request.
  If all builds and tests pass, the job `dependabot-merge` in `.github/workflows/build.yml` merges it ("Squash and
  merge") and starts the release via workflow_dispatch (a merge with the `GITHUB_TOKEN` does not trigger the push
  event). Updates that only change `.github/` are merged without a release. Failing updates stay open.
- **Application icon:** `src/MediaRenamer/Assets/icon.svg`, `icon.ico` and `icon-256.png` are generated from the
  vector description in `tests/MediaRenamer.Tests/IconGenerator.cs`; never edit them directly. After changing the icon:
  `SCREENSHOT_DIR=/tmp/shots dotnet test --project tests/MediaRenamer.Tests -- --explicit only --filter-class *IconGenerator`
  and check `/tmp/shots/icon-preview.png`.
- **Executable for manual tests:** after every code change, publish a Windows executable into `out/win-x64/`
  (ignored by git; the workspace is shared with the host, the maintainer tests `out\win-x64\MediaRenamer.exe` in
  the repository folder on the host):
  `dotnet publish src/MediaRenamer -c Release -r win-x64 --self-contained -p:PublishSingleFile=true --output out/win-x64`.
  Check the timestamp afterwards, otherwise an outdated executable is tested, and mention the path in the answer.
- **Checking the UI without a display:** `ScreenshotTests` renders the windows headless (Avalonia.Headless with Skia)
  with test data and saves PNGs: `SCREENSHOT_DIR=/tmp/shots dotnet test --project tests/MediaRenamer.Tests -- --explicit only`,
  then look at the images (`SCREENSHOT_CULTURE=de` for the German UI, which has longer texts). Do this after every
  visible change of the UI.
- The application is started with folder paths as command line arguments (e.g. via the Windows "Send to" menu) and
  the options `--lang=`, `--theme=` (requirements E-11), see `Program.cs`.
- **Sandbox setup:** the maintainer creates sandboxes with the sandbox kits `dotnet` and `fonts` (maintained outside
  this repository). `dotnet` preinstalls the .NET 11 SDK and the .NET 10 runtime, which the tests need (the SDK 11
  only contains the .NET 11 runtime), and puts `dotnet` on the `PATH` (`SBX_KIT_DOTNET=1`); `fonts` provides the
  native libraries for the Skia-based screenshot tests. Check with `dotnet --list-sdks` and `dotnet --list-runtimes`;
  nothing has to be installed then. Only if `dotnet` is missing, or the installed SDK does not satisfy `global.json`,
  install it into `~/.dotnet` and put it first on the `PATH` in every command:

  ```bash
  curl -sSL -o /tmp/dotnet-install.sh https://dot.net/v1/dotnet-install.sh
  bash /tmp/dotnet-install.sh --jsonfile global.json --install-dir ~/.dotnet
  bash /tmp/dotnet-install.sh --channel 10.0 --runtime dotnet --install-dir ~/.dotnet
  export DOTNET_ROOT=$HOME/.dotnet PATH=$HOME/.dotnet:$PATH DOTNET_CLI_TELEMETRY_OPTOUT=1
  ```

  Network access needed (ask the maintainer to allow it; the `dotnet` kit already opens the first three):
  `api.nuget.org` (build), `dot.net`, `builds.dotnet.microsoft.com` (installing .NET manually);
  `api.themoviedb.org`, `image.tmdb.org` (TMDB tests); `api.github.com`, `github.com`,
  `release-assets.githubusercontent.com` (update tests, CI status); `productionresultssa*.blob.core.windows.net`
  (CI job logs). There is no display, so the UI can only be checked with screenshots (see above).
- **Images for the maintainer:** copy screenshots and previews into `out/` (ignored by git); the maintainer opens them
  on the host in the `out\` folder of the repository and also puts own screenshots there.
- All text files use LF line endings.
- TMDB API key: locally in `.env` (ignored by git, template `.env.example`), in CI the repository secret
  `TMDB_API_KEY`. `src/MediaRenamer/EmbeddedTmdbApiKey.targets` embeds it at build time into the generated class
  `EmbeddedTmdbApiKey` (in `obj/`); at runtime the environment variable takes precedence. Never commit the key and
  never print it (also not from the generated file).
- Tests against the real TMDB API and the real GitHub releases (self-update) are marked `Explicit`; the TMDB tests need
  the key in the environment: `set -a; . ./.env; set +a; dotnet test -- --explicit only`. The `.env` file exists in
  the workspace (it is shared with the host, but not part of the repository).

## Git

- Changes may be **committed** without asking.
- **Agents never push.** Pushing is always done by the maintainer, also when asked "push?" or after an approval in an
  earlier conversation. This also covers force pushes, tags, merging pull requests on GitHub and anything else that
  changes the state on GitHub. Leave the commits local and tell the maintainer which commits are ready to be pushed.
- Reason: every push to `main` automatically creates a public GitHub release via the workflow `Build & Release`.
- `#minor` or `#major` in a commit message increases the release version accordingly (default: patch).
  Only use these keywords when explicitly requested.

## Git workflow

- **Commits:** Every change may be committed directly without asking.
  Stage only the files that belong to the change (no pure line-ending changes).
- **Push:** Never push (see above); the maintainer pushes.
- **Amend:** If two thematically related changes are requested right after each other and the previous commit
  has not been pushed yet, fold the second change into it with `git commit --amend` instead of creating a new commit.
  Verify beforehand that the commit is really local (e.g. `git status` / `git log origin/main..HEAD`).
  Never amend commits that have already been pushed.
- **Linear history, no merge commits:** PRs are taken over by fast-forward
  (`git fetch && git merge --ff-only origin/<pr-branch>`, then the maintainer pushes). If a fast-forward is not possible,
  rebase the PR branch first.
  Dependabot only rebases its PRs on conflicts, and for grouped multi-ecosystem PRs it did not react to
  `@dependabot rebase`. In that case the maintainer merges the PR on GitHub with **"Squash and merge"**: GitHub signs that commit,
  whereas commits created by "Rebase and merge" (and "Update with rebase") are unsigned.
- **Fetching in the sandbox:** `origin` may be an SSH URL taken over from the host, but SSH does not work in the
  sandbox. The sandbox kit `git-https-rewrite` rewrites GitHub SSH URLs to HTTPS (`url.<base>.insteadOf` in
  `/etc/gitconfig`), so `git fetch` and `origin/...` refs work as usual; never change the remote URL.
  `git remote -v` shows the rewritten HTTPS URL; the configured one is `git config --get remote.origin.url`. If
  `git fetch` fails with `Host key verification failed`, the kit is missing: tell the maintainer.
- **Lost objects in the sandbox:** occasionally `git commit` fails with `invalid object ... Error building trees`: an
  object written by `git add` did not arrive on the mounted workspace, and `git add` does not write it again. Fix:
  `git hash-object -w <file>` for the named file, then commit again; `git fsck --no-dangling` should report nothing.
- **Author and signatures:** All commits must be signed. The maintainer creates sandboxes with the sandbox kit
  `git-gpg-sign`: it takes `user.name`/`user.email` from the host git config and imports the GPG key from the
  mounted Gpg4win homedir, so a plain `git commit` is attributed to the maintainer and signed. Never pass
  `-c user.name=`/`-c user.email=` or `GIT_AUTHOR_*`/`GIT_COMMITTER_*`, and never type an e-mail address into a
  command: e-mail addresses can appear redacted to agents (e.g. as `[EMAIL_REDACTED]`), and copying such a
  placeholder produces a wrong author and a failed signature. Verify with `git log --show-signature -1`
  ("Good signature"). If `git config user.email` is empty or `gpg --list-secret-keys` shows no key, the kit is
  missing: stop and ask the maintainer instead of working around it; never copy private keys into the workspace.

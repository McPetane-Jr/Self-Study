# Nix Lessons 8 → End (Derivations in Practice)

> Lessons 1–7 gave you the **language**. Lessons 8+ give you the **craft**: actually building software with it, ending at the level of Ash's HPL derivation and beyond.

## Quick recap of where we stopped (Lessons 1–7)

- **Names & values**: `{ }` attribute sets, `rec { }`, `let ... in`, `.` access, `with`, `inherit`. Every assignment ends in `;`.
- **Functions**: one argument always (`x: body`); nested functions fake multiple arguments; destructuring `{a, b ? 0, ...}@args:`.
- **Libraries**: `builtins` (inside the interpreter), `import` (loads a `.nix` file), `pkgs.lib` (helpers written in Nix).
- **Impurities**: reading files/fetching URLs is the one crack in "purely functional"; results go into the **Nix store**.
- **Derivations**: `stdenv.mkDerivation` describes a build; interpolating one (`"${pkgs.nix}"`) builds it and returns its **store path**.
- **Worked examples**: shell environment, NixOS config, package definition.

> Right now we are basically trying to move from *reading* derivations to *running and writing* them, so we can understand Ash's HPL build line by line.

---

## Lesson 8 — Running a derivation: `nix-build` and `nix-shell`

**Building** = asking Nix to actually execute a derivation's recipe and put the result in the Nix store. Until now we only *described* builds.

### `nix-build`
```
nix-build hpl.nix
```
- **`nix-build`** = the command that evaluates a `.nix` file, builds the derivation it returns, and prints the resulting store path.
- It also creates a symlink called **`result`** in your current folder pointing at that store path (a **symlink** = a shortcut file that points to another location). So `./result/bin/xhpl` is your built program.
- If you give no filename, it looks for `default.nix` in the current folder (same rule as `import` on a directory).

Useful flags (each one individually):
- **`-A name`** = build only the attribute called `name` from a file that returns a big attribute set (e.g. `nix-build '<nixpkgs>' -A hello`).
- **`-E 'expr'`** = build an expression typed directly on the command line instead of from a file.
- **`-o name`** = call the symlink `name` instead of `result`.
- **`--arg key value`** = pass a value into a file whose top is a function (`{ pkgs ? ... }:`).

### `nix-shell`
```
nix-shell hpl.nix
```
- **`nix-shell`** = opens a shell where the **build inputs** of the derivation (compilers, MPI, libraries) are already on your `PATH`, *without* building the derivation itself. Great for experimenting.
- **`-p pkg1 pkg2`** = instead of a file, just give me a temporary shell containing these packages (e.g. `nix-shell -p openmpi gcc`).
- Your prompt changes to something like `[nix-shell:~/HPC]$`. Look back at your photo: that prompt means the HPL run was done *inside* a nix-shell.

### Recall that this means...
- **Store path** = the hash-named location (`/nix/store/<hash>-name`) where a build result lives.
- **PATH** = the list of folders your shell searches when you type a command.

**Check yourself:** after `nix-build hpl.nix`, where is the `xhpl` program? (Answer: `./result/bin/xhpl`, which is really inside `/nix/store/...-hpl-2.3/bin/`.)

---

## Lesson 9 — Phases (the heart of `mkDerivation`)

**Phase** = one named stage of a build, written as a shell script inside a Nix string. `stdenv.mkDerivation` runs the phases in a fixed order.

| Order | Phase | What it does by default |
|---|---|---|
| 1 | `unpackPhase` | Extracts `src` (e.g. the `.tar.gz`) and moves you *into* the extracted folder |
| 2 | `patchPhase` | Applies any patches you list |
| 3 | `configurePhase` | Runs `./configure` **if it exists** |
| 4 | `buildPhase` | Runs `make` |
| 5 | `checkPhase` | Runs tests (off unless `doCheck = true;`) |
| 6 | `installPhase` | Runs `make install` |
| 7 | `fixupPhase` | Cleans up (e.g. fixes script shebangs) |

- If you write `configurePhase = '' ... '';` you **replace** that phase completely. That is exactly what Ash did, because HPL has no `./configure`; you tell it what to do through a hand-written `Make.Jargon` file.
- If you don't write a phase, the default runs. That's why tiny packages can be just `src` + `buildInputs`.

### Variables you'll see inside phases
- **`$out`** = the store path where your result must be installed. Your `installPhase` *must* put files here (e.g. `$out/bin`), otherwise the build "succeeds" with nothing in it.
- **`$src`** = path to the fetched source.
- **`$(pwd)`** = bash for "the current folder" (HPL's build needs its own top directory).

### The sandbox rule
**Sandbox** = Nix runs builds in an isolated environment: no internet, no access to your home folder, only the declared inputs. This is *why* `fetchurl` (with a hash) is the only way to download things, and why everything the build needs must be listed as an input.

### The `''` string gotchas (very common bugs)
- Phases are **indented strings** (`'' ... ''`), so Nix removes the shared leading whitespace. Ash's Makefile content sits flush-left and `EOF` is at the start of its line on purpose (a heredoc terminator must be at column 0).
- In an indented string, `${...}` is **Nix** interpolation. To write a literal bash `${VAR}`, escape it as `''${VAR}`. `$(...)` and `$VAR` (no braces) are untouched.
- Heredoc recall: `cat > file << 'EOF' ... EOF`
  - **`cat`** = print text; **`>`** = write it into a file (overwriting); **`<< 'EOF'`** = "everything until a line saying EOF is the input"; the quotes around `EOF` stop bash from expanding `$` inside.
  - Because Nix substitutes `${pkgs.openblas}` *before* bash ever runs, the Makefile ends up containing the real store path.

> Right now we are basically learning the "script skeleton" of a build so we can read Ash's three phases without fear.

**Check yourself:** what happens if you forget to put anything in `$out`? (The build finishes but your package is empty.)

---

## Lesson 10 — `nativeBuildInputs` vs `buildInputs`

- **`nativeBuildInputs`** = tools that must *run during the build* (compilers, `make`, `cmake`, `pkg-config`, `mpicc`).
- **`buildInputs`** = libraries your program is *linked against* (e.g. `openblas`).
- Both put the packages on the build environment's search paths, so `mpicc` and the BLAS headers are findable.
- The split matters most for **cross-compilation** (building for a different CPU): native inputs run on the build machine, `buildInputs` are for the target machine. For ordinary builds, getting it roughly right is enough.
- Ash's file: `openmpi` is in both on purpose, since `mpicc` is a build tool *and* MPI is a library the program uses.

Tidy-up idea (optional): `stdenv` already includes `gcc` and `gnumake`, so listing them again is harmless but redundant.

**Interpolating a package** (`${pkgs.openblas}`) gives its store path. That's how the Makefile says `LAdir = /nix/store/...-openblas-.../` without anyone hard-coding a path.

> Recall: **derivation** = a build recipe; interpolating it builds it and returns its store path (Lesson 6).

**Check yourself:** `cmake` or `openblas` — which goes in `nativeBuildInputs`? (`cmake`.)

---

## Lesson 11 — `fetchurl` and hashes

**Fixed-output derivation** = a download whose expected hash you declare up front. Nix allows network access for it *only* because it can verify the result matches.

```nix
src = pkgs.fetchurl {
  url = "https://netlib.org/benchmark/hpl/hpl-${version}.tar.gz";
  sha256 = "sha256-MsXBfSIzDm8jN7aBre1RY3+2AI0/DrfCd7Fj+t1hKDA=";
};
```
- **`${version}`** works here because the attribute set is `rec` (Lesson 2).
- **SRI hash** = the modern format `sha256-<base64>=`.
- If the real file's hash differs from the one you wrote, the build **fails** (this is the safety feature).

### How to get the hash for a new package
1. **Trick method**: put a fake hash (`sha256 = lib.fakeHash;` or `""`), run the build, and the error says `got: sha256-...`. Copy that in.
2. **Prefetch method**:
   ```
   nix-prefetch-url --type sha256 https://netlib.org/benchmark/hpl/hpl-2.3.tar.gz
   ```
   - **`--type sha256`** = which hash algorithm to use; this prints a hash you can convert with `nix hash to-sri` if needed.

⚠️ **Check your copy of Ash's file:** the pasted `sha256 = "sha256-...=` has the closing quote on the *next line*, which would put a newline inside the string. That may just be a paste artifact, but it's a classic reason for a hash mismatch.

---

## Lesson 12 — Reading Ash's HPL derivation line by line

**HPL** = High-Performance Linpack, the benchmark that solves a huge dense linear system to measure a cluster's floating-point speed (used to rank supercomputers).

```nix
{pkgs ? import <nixpkgs> {} }:
```
→ A **function** (Lesson 3) with a destructured argument and a **default** (`?`). Uses `<nixpkgs>`, a lookup path, which is fine for learning but is what flakes later fix.

```nix
pkgs.stdenv.mkDerivation rec {
    pname = "hpl";
    version = "2.3";
```
→ `mkDerivation` (Lesson 6) with `rec` (Lesson 2) so `version` can be reused.

```nix
    src = pkgs.fetchurl { ... };
```
→ A **fetcher** + hash (Lesson 11).

```nix
    nativeBuildInputs = [ pkgs.gcc pkgs.gnumake pkgs.openmpi ];
    buildInputs = [pkgs.openmpi pkgs.openblas];
```
→ Lesson 10.

```nix
    configurePhase = '' ... '';
```
→ Replaces the default phase. Inside:
- `cp setup/Make.Linux_PII_CBLAS Make.Jargon` copies a template... but the next command (`cat > Make.Jargon`) **overwrites it**, so the `cp` is redundant.
- The heredoc writes a whole Makefile. Key lines:
  - `ARCH = Jargon` names the build configuration.
  - `LAdir = ${pkgs.openblas}` is **Nix interpolation** giving the BLAS store path (**BLAS** = Basic Linear Algebra Subprograms, the math library HPL calls).
  - `CC = mpicc` uses the MPI compiler wrapper.
  - `-O3 -funroll-loops -fomit-frame-pointer` are optimisation flags (**`-O3`** = aggressive optimisation level 3).
- `sed -i "s|^TOPdir.*| TOPdir = $(pwd)|" Make.Jargon`
  - **`sed`** = stream editor for find-and-replace; **`-i`** = edit the file in place; **`s|a|b|`** = substitute `a` with `b` (here `|` is the separator instead of `/`); **`^TOPdir.*`** = a line starting with `TOPdir`.

```nix
    buildPhase = '' make arch=Jargon '';
    installPhase = '' mkdir -p $out/bin; cp bin/Jargon/xhpl $out/bin/ '';
```
- **`mkdir -p`** = create the folder, and parents if needed, without erroring if it exists.
- Only the `xhpl` binary is installed.

### What your photo shows
- `864 tests completed and passed residual checks` = **correctness proof of concept**.
- The `HPL.dat` file lists tiny problem sizes (`Ns` around 29–35), so the Gflops figures are meaningless. A real benchmark uses huge `N` that fills memory.
- Recall from your technical notes: when you tune for real runs, `-march` must match the actual CPU (use `-march=native` when unsure); Rpeak is a ceiling, not a promise.

### Clean-up ideas for the next version (the "nixifying" Justin mentioned)
- Delete the redundant `cp`.
- Use `substituteInPlace` (a Nixpkgs helper that does safe in-place text replacement) instead of heavy `sed`.
- Ship `HPL.dat` or a wrapper script in `$out` so running it is one command.
- Drop `gcc`/`gnumake` from the list (already in `stdenv`).

> Right now we are basically proving you can read a real derivation end to end, which is Ash's level.

---

## Lesson 13 — NixOS and the FHS problem

**FHS (Filesystem Hierarchy Standard)** = the normal Linux layout (`/usr/lib`, `/lib64`, `/usr/bin`...) that most downloadable software assumes exists.

- NixOS puts everything in `/nix/store` instead, so a pre-built binary that looks for `/lib64/ld-linux-x86-64.so.2` (the **dynamic loader**, the program that loads shared libraries at start-up) fails with the confusing "No such file or directory" even though the binary exists.
- That is exactly why Intel's installer-style oneAPI doesn't just run on NixOS.

Ways out, from best to worst:
1. **Use a package that already exists** (`search.nixos.org/packages`). Everything on NixOS must be *packaged*, so this is Justin's hint.
2. **`autoPatchelfHook`** = a build hook that rewrites a binary's loader and library paths (using **`patchelf`**) so it works in the store.
3. **`buildFHSEnv`** = creates a sandbox that fakes a normal FHS layout for one program. Ash's "make an FHS" idea.
4. **`nix-ld`** = a NixOS option that provides a stand-in loader for foreign binaries.

(You on WSL2 Ubuntu don't hit this; Ubuntu *is* FHS. It's a NixOS-machine issue.)

---

## Lesson 14 — Finding packages: Nixpkgs, NUR, and the oneAPI link

- **Nixpkgs** = the official, reviewed package collection (search it at `search.nixos.org/packages`).
- **NUR (Nix User Repository)** = a separate, community-run collection where people publish their own packages without nixpkgs review. Good for niche or brand-new software; trust it less.
- Heads-up on the mentor's link: it points to `NixOS/nixpkgs/.../pkgs/by-name/in/intel-oneapi-toolkit/package.nix`, which is a path **inside nixpkgs itself** (on the `nixos-26.05` branch), not NUR. I couldn't open the page just now (rate limit), so open it yourself and confirm; it doesn't change the plan either way.
- **`pkgs/by-name`** = nixpkgs' folder convention: package `foo` lives at `pkgs/by-name/fo/foo/package.nix`.
- If a package is marked **unfree** (proprietary licence), you must allow it: `nixpkgs.config.allowUnfree = true;` on NixOS, or `NIXPKGS_ALLOW_UNFREE=1` with `--impure` for one-off commands.
- Technical reminder from your notes: Intel MKL's CPU dispatcher can underperform on AMD hardware. Benchmark on your actual nodes before committing to oneAPI.

---

## Lesson 15 — Reading a real `package.nix` (structure checklist)

When you open the oneAPI file, tick these off (each is something you already know):
- **Top line**: a function whose destructured arguments list its dependencies (`{ lib, stdenv, fetchurl, autoPatchelfHook, ... }:`).
- **`src`**: how it fetches (fixed hash?).
- **Which phases are overridden**, and what `installPhase` puts in `$out`.
- **Hooks**: names in `nativeBuildInputs` ending in `Hook` (e.g. `autoPatchelfHook`, `makeWrapper`). **Hook** = a pre-packaged bit of build behaviour you just list as an input.
- **Wrappers**: `makeWrapper` / `wrapProgram` create a launcher script that sets environment variables (like library paths) before running the real program.
- **`passthru`** (extra info attached for other tools) and **`meta`** (description, licence, platforms).
- **`runHook preInstall` / `postInstall`** inside phases = extension points other code can attach to.

> Right now we are basically learning to *navigate* a professional package so we can borrow its patterns instead of inventing them.

---

## Lesson 16 — Flakes in practice

**Flake** = a project with a `flake.nix` that declares its inputs (pinned exactly in `flake.lock`) and its outputs (packages, shells, NixOS configs). It removes the `<nixpkgs>` guesswork.

Enable once (flakes are still behind an experimental switch). Add to `~/.config/nix/nix.conf`:
```
experimental-features = nix-command flakes
```

Minimal flake wrapping Ash-style HPL:
```nix
{
  description = "HPL benchmark";

  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-26.05";

  outputs = { self, nixpkgs }:
    let
      system = "x86_64-linux";
      pkgs = nixpkgs.legacyPackages.${system};
    in {
      packages.${system}.default = import ./hpl.nix { inherit pkgs; };
      devShells.${system}.default = pkgs.mkShell {
        packages = [ pkgs.openmpi pkgs.openblas ];
      };
    };
}
```
Read it with old lessons: `outputs` is a **function** with a destructured argument (Lesson 3); `inherit pkgs` (Lesson 2); `${system}` is interpolation (Lesson 1).

Commands:
- **`nix build`** = build the default package (replaces `nix-build`).
- **`nix develop`** = enter the dev shell (replaces `nix-shell`).
- **`nix run`** = build and run the default app.
- **`nix flake update`** = refresh `flake.lock` to newer input versions.
- **`nix flake show`** = list what the flake provides.
- Gotcha: inside a git repo, flake files must be **tracked** (`git add flake.nix`) or Nix won't see them.

Why it matters for the team: commit `flake.nix` + `flake.lock` to GitHub and everyone (and the final "teardown and respawn" proof) gets the identical build.

---

## Lesson 17 — Capstone (build your own)

### Task A — Your first tiny derivation
`hello.nix`:
```nix
{ pkgs ? import <nixpkgs> {} }:
pkgs.stdenv.mkDerivation {
  pname = "hello-pride";
  version = "0.1";
  dontUnpack = true;
  buildPhase = ''
    echo '#!/bin/sh' > hello
    echo 'echo "Hello from my first derivation"' >> hello
    chmod +x hello
  '';
  installPhase = ''
    mkdir -p $out/bin
    cp hello $out/bin/
  '';
}
```
- **`dontUnpack = true;`** = skip the unpack phase (there's no `src`).
- Run: `nix-build hello.nix` then `./result/bin/hello`.

### Task B — Your own importable files (the promised capstone)
`mylib.nix`:
```nix
{
  square = x: x * x;
  greet = { name, greeting ? "Hello" }: "${greeting}, ${name}!";
}
```
`main.nix`:
```nix
let
  mylib = import ./mylib.nix;
in {
  nine = mylib.square 3;
  hi = mylib.greet { name = "Pride"; };
}
```
Run: `nix-instantiate --eval --strict main.nix` (**`--eval`** = just evaluate, don't build; **`--strict`** = fully evaluate nested values).
Expected: `{ hi = "Hello, Pride!"; nine = 9; }`

### Task C — Rebuild HPL yourself
1. Copy Ash's derivation, get the hash fresh with the fake-hash trick.
2. Remove the redundant `cp`.
3. Make `installPhase` also install a small `run-hpl` wrapper script.
4. Run a tiny `HPL.dat` and confirm all tests pass.
5. Wrap it in the Lesson 16 flake.

### Task D — Prepare for oneAPI
Open the intel-oneapi-toolkit `package.nix`, fill in the Lesson 15 checklist, and write 5 bullets on what it does that HPL doesn't.

---

## 5-day schedule mapped to lessons

- **Day 1**: re-check Lessons 1–7 + Lesson 8 (`nix-build`, `nix-shell`).
- **Day 2**: Lessons 9–10 + Task A.
- **Day 3**: Lessons 11–12 + Task C steps 1–4.
- **Day 4**: Lessons 13–15 + Task D.
- **Day 5**: Lesson 16 + Task B + write your status recap for the team.

## Glossary (one line each)
- **Derivation** = a build recipe. **Store path** = where its result lives.
- **Phase** = a named build stage. **Hook** = reusable build behaviour.
- **Sandbox** = isolated build environment. **Fixed-output derivation** = download with a declared hash.
- **FHS** = standard Linux folder layout NixOS doesn't use. **NUR** = community package repo.
- **Flake** = pinned, reproducible project definition.
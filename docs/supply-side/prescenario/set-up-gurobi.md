# Set up Gurobi

This page tells you how to set up a computer so that **Run in Gurobi** on the Gold page can solve
a MACRO case. You need Julia and a Gurobi licence. You do not need to install the Gurobi
software yourself: the first run downloads it into a Julia environment. The steps are for
Windows, macOS and Linux. If you already run MACRO with Gurobi, see
[If you already run MACRO with Gurobi](#if-you-already-run-macro-with-gurobi).

The deployed server does not run cases. Do these steps on your own computer, where you run the
pre-scenario pages with `make run-local`.

## If you already run MACRO with Gurobi

If you already solve MACRO cases with Gurobi from Julia, use your own Julia environment. Then
the run uses your MacroEnergy.jl, your Gurobi version and your licence as they are, and nothing
is downloaded.

1. Find the folder of your Julia environment. It is the folder you give to `--project` when
   you run a case, and it holds a `Project.toml` that lists MacroEnergy and Gurobi. If you run
   `julia run.jl` without `--project`, it is your default environment:

    | System | Default environment folder |
    |---|---|
    | Windows | `C:/Users/<you>/.julia/environments/v1.x` |
    | macOS | `/Users/<you>/.julia/environments/v1.x` |
    | Linux | `/home/<you>/.julia/environments/v1.x` |

    Replace `v1.x` with your Julia version, for example `v1.11`.

2. Check that the environment can load both and finds your licence:

    ```
    julia --project=/path/to/your/env -e "using MacroEnergy, Gurobi; Gurobi.Env()"
    ```

    It prints the licence type (for example `Academic license`). If it prints an error, fix
    that first, as you would for your own runs.

3. In `supply-side/local.mk`, add this line (create the file if it is not there):

    ```
    export GUROBI_PROJECT = /path/to/your/env
    ```

4. Restart `make run-local`, then click **Run in Gurobi** on a case.

With `GUROBI_PROJECT`, the run uses the MacroEnergy.jl of your environment. `MACROENERGY_DIR`
does not change it. To run a different MacroEnergy.jl, point your environment at it:
start `julia --project=/path/to/your/env`, then type
`using Pkg; Pkg.develop(path="/path/to/MacroEnergy.jl")`.

If you have a Gurobi licence but no Julia environment with MacroEnergy, follow the steps below
and skip step 2: the run finds your licence by itself.

## 1. Install Julia

Install Julia with `juliaup`, the official installer.

| System | Command |
|---|---|
| Windows | In PowerShell: `winget install --name Julia --id 9NJNWW8PVKMN -e -s msstore` |
| macOS | In Terminal: `curl -fsSL https://install.julialang.org \| sh` |
| Linux | In a terminal: `curl -fsSL https://install.julialang.org \| sh` |

1. Close the terminal and open a new one.
2. Run `julia --version`. It must print a version number.
3. If `julia` is not found, set `JULIA` to the full path of the Julia program in `local.mk`
   (see step 3).

## 2. Get a Gurobi licence

The run uses **Gurobi 13**. A licence for an older Gurobi version can be refused. Then get a new
licence, or use your own Julia environment with your Gurobi version (`GUROBI_PROJECT`, step 3).

### Academic licence (named-user)

1. Register at [gurobi.com](https://www.gurobi.com) with your university email address.
2. In the Gurobi User Portal, request a **Named-User Academic** licence. Copy the licence key
   (a line such as `grbgetkey 1a2b3c4d-...`).
3. Install the Gurobi Optimizer from the Gurobi download page. It contains the `grbgetkey`
   program.

    | System | Installer | Where `grbgetkey` is |
    |---|---|---|
    | Windows | `.msi` | On the PATH after the install |
    | macOS | `.pkg` | On the PATH after the install |
    | Linux | `.tar.gz` (unpack it, for example to `/opt`) | `<unpacked folder>/linux64/bin/grbgetkey` |

4. Connect to the university network (or its VPN). Gurobi checks this one time.
5. Run the licence key command, for example `grbgetkey 1a2b3c4d-...`.
6. When `grbgetkey` asks where to save the licence, accept the default (your home folder).

### Academic licence (WLS, for laptops off campus)

1. In the Gurobi User Portal, request a **WLS Academic** licence.
2. Download its `gurobi.lic` file from the Gurobi Web License Manager.
3. Put the file in your home folder (see the table below). A WLS licence needs an internet
   connection while Gurobi runs.

### Where Gurobi looks for the licence

Gurobi finds `gurobi.lic` by itself in these folders:

| System | Folders |
|---|---|
| Windows | `C:\Users\<you>\gurobi.lic`, `C:\gurobi\gurobi.lic` |
| macOS | `/Users/<you>/gurobi.lic`, `/Library/gurobi/gurobi.lic` |
| Linux | `/home/<you>/gurobi.lic`, `/opt/gurobi/gurobi.lic` |

If the file is in a different folder, set `GRB_LICENSE_FILE` to its full path (see step 3).

## 3. Settings in `local.mk` (optional)

`local.mk` is in the `supply-side` folder. Create it if it is not there. Git ignores it. Each
setting is one line. Restart `make run-local` after you change it.

| Setting | When you need it | Example line |
|---|---|---|
| `MACROENERGY_DIR` | To run with your own MacroEnergy.jl repository ([details](set-up-the-ui.md#use-your-own-macroenergyjl)) | `MACROENERGY_DIR = /path/to/MacroEnergy.jl` |
| `GRB_LICENSE_FILE` | The licence is not in a folder from the table above | `export GRB_LICENSE_FILE = /path/to/gurobi.lic` |
| `GUROBI_PROJECT` | You already have a Julia environment with MacroEnergy and Gurobi that works | `export GUROBI_PROJECT = /path/to/your/env` |
| `JULIA` | `julia` is not on the PATH | `export JULIA = /path/to/julia` |

On Windows, write paths with forward slashes, for example `C:/Users/you/gurobi.lic`.

With `GUROBI_PROJECT`, the run uses your environment and its Gurobi version as they are. Use
this when your licence is for an older Gurobi version.

## 4. Run a case

1. Start the pages with `make run-local`.
2. On **3. Gold**, in **Cases**, click **Run in Gurobi** on a case.
3. The first run makes the Julia environment `gurobi_env/` in the `supply-side` folder. It
   downloads MacroEnergy's packages and Gurobi, so it takes some minutes. Later runs start at once.
4. **log (live)** shows the run. When it is done, **Download results** gives the results as a zip.

Only one job runs at a time. Builds and checks wait until the run ends.

To check only the licence, after the first run, run this in the `supply-side` folder:

```
julia --project=gurobi_env -e "using Gurobi; Gurobi.Env()"
```

It prints the licence type (for example `Academic license`) if Gurobi finds a valid licence.

## When something goes wrong

The **Gurobi run** cell shows why the run stopped. The **log** link has the full output.

| Message | What to do |
|---|---|
| Julia is not installed | Do step 1, or set `JULIA` in `local.mk`. Restart `make run-local`. |
| No Gurobi licence on this computer | Do step 2. If the licence is in another folder, set `GRB_LICENSE_FILE`. |
| Your Gurobi licence is for another Gurobi version | Get a licence for Gurobi 13, or set `GUROBI_PROJECT` to an environment with your Gurobi version. |
| Your Gurobi licence is for another computer | A named-user licence works on one computer. Get one for this computer. |
| Your Gurobi licence has expired | Get a new licence (step 2). |
| Gurobi could not reach its licence server | A WLS licence needs the internet. Check the connection. |
| Setting up the Julia environment for Gurobi stopped | Check the internet connection, then run again. The log shows the package that failed. |
| Any other message | Open the log. The last lines show where the run stopped. |

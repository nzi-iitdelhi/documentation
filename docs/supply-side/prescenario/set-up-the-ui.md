# Set up the pre-scenario UI

This page sets up the pre-scenario web pages (**1. Inputs**, **2. Bronze + Silver**,
**3. Gold**) on your own computer, so you can upload inputs, build, and make and check MACRO
cases in a browser. The pages need the Python API and the Next.js web app. The **Run check**
button also needs Julia, MACRO Diagnostics and the reference case. The pages do not need the
scenario side's base case, so `make data` and `make init` are not part of this setup.

For the pipeline from the command line only, see [Set up locally](set-up-locally.md). For
what each page does, see [Build a MACRO case](build-a-case.md).

## How the pieces fit

```text
  browser ──▶ Next.js web app (web/, port 3000)
                │  proxies every /api/* request
                ▼
              Python API (supply_side serve, port 8002)
                │  runs one job at a time, in the same process
                ├──▶ build: input set → Bronze + Silver   (Python)
                ├──▶ case:  Silver build → MACRO case     (Python)
                └──▶ check: MACRO Diagnostics on a case   (Julia, in a subprocess)
                │
                ▼
              runs/prescenario-ui/  input sets, prescenario.sqlite, cases, job logs
```

The browser talks only to the web app. The web app sends every `/api/*` request on to the
API, so there is no CORS setup and only one address to open.

## What you need

| Piece | Version | Needed for | Where it comes from |
|---|---|---|---|
| git and access to [`nzi-iitdelhi/supply-side`](https://github.com/nzi-iitdelhi/supply-side) | | Everything | Your maintainer adds you to the organisation |
| Python with [`uv`](https://docs.astral.sh/uv/) | 3.10 or newer | The API, builds and cases | `uv` installs the packages from `uv.lock` |
| MacroEnergy.jl (a git checkout) | the pinned commit | Builds (MACRO's default values) and checks | `make setup` clones it |
| Node.js and npm | 20 or newer | The web app | <https://nodejs.org/> |
| Julia | 1.10 or newer | **Run check** only | <https://julialang.org/install/> |
| MACRO Diagnostics (`Macro_Diagnostics-0.1.2.zip`) | 0.1.2 | **Run check** only | The team's shared folder. Not in git. |
| The 5-region reference case (`electricity_fiveZ_2076_csv_Ref_ap`) | | **Run check** on the default case | The team's shared folder. Not in git. |

The input files are already in the repository (`inputs/`). The first time the pages open,
they become input set 1.

## 1. Install

```bash
git clone git@github.com:nzi-iitdelhi/supply-side.git
cd supply-side
make setup                         # Python packages + MacroEnergy.jl, about 4 minutes
cd web && npm install && cd ..     # web packages, under a minute
```

`make ui` also runs `npm install` the first time if `web/node_modules/` is missing, so the
last line is optional.

## 2. Set up the check (optional)

Skip this step if you do not need **Run check**. Everything else works without it.

1. Install Julia 1.10 or newer, and check that `julia --version` works in a new terminal.
2. Unzip `Macro_Diagnostics-0.1.2.zip`. The package is one level down in the zip, in
   `Macro_Diagnostics-0.1.2/Macro_Diagnostics/`. Move that inner `Macro_Diagnostics` folder
   into the repository, so that `supply-side/Macro_Diagnostics/Project.toml` exists. Git
   ignores this folder.
3. Install its Julia packages, once. This takes about 5 minutes, most of it precompiling:

    ```bash
    julia --project=Macro_Diagnostics -e "using Pkg; Pkg.instantiate()"
    ```

4. Put the reference case next to the repository folder, so the layout is:

    ```text
    some-folder/
    ├── supply-side/
    └── electricity_fiveZ_2076_csv_Ref_ap/
    ```

    A symbolic link works. To keep it somewhere else, set `MACRO_REF` (see section 6).

## 3. Start the API and the web app

Use two terminals, both in the `supply-side` folder. A terminal multiplexer such as `tmux`
keeps them running after you close the window.

```bash
make api    # terminal 1: the API on http://127.0.0.1:8002
make ui     # terminal 2: the web app on http://localhost:3000
```

The API is ready when it prints `Application startup complete.` The web app is ready when it
prints `Ready`. Open <http://localhost:3000/prescenario>. The first page load compiles the
page and takes a few seconds.

!!! note "Not `make run-local`"
    `make run-local` starts both together, but it first stages the scenario side's base case
    (`make data`), which needs the reference case copied into `data/`. The pre-scenario pages do
    not use it, so `make api` and `make ui` are the shorter path. If you have the scenario side
    set up already, `make run-local` works too.

To stop, press Ctrl-C in each terminal. A job that is running when the API stops is marked
failed (`stopped: the server restarted`). Start it again from the page.

## 4. Check that it works

Do these in order. Times are from a laptop.

| Step | On the page | Expected result | Time |
|---|---|---|---|
| 1 | **1. Inputs** | Input set 1, note `repository inputs/` | Instant |
| 2 | **2. Bronze + Silver**: **Nothing: full build**, input set 1, build | Build 1 done; its log ends with `Silver build 1: … rows` | About 1 minute |
| 3 | **3. Gold**: Silver build 1, change nothing, **Build case** | A row in **Cases** with **zip**, **settings**, **network** | About 20 seconds |
| 4 | **Run check** on that case | `0 errors, 0 assets, 0 nodes`; the **assets**, **nodes** and **topology** reports open | About 20 seconds |

If all four pass, the setup is complete. To try an upload, change one value in
`inputs/projections/ECT_Costs_2024-76.csv` in a copy, upload the copy on **1. Inputs** (it
becomes set 2), then on **2. Bronze + Silver** build on top of build 1 with **NZI
projections** from set 2.

## 5. Where the files go

Everything the pages make is under `runs/prescenario-ui/` in the repository. Git ignores it.

| Path | What |
|---|---|
| `inputs/<n>/` | Input set n. `set.json` says what changed. Files the same as in the set before are hard links, so sets take little disk. |
| `prescenario.sqlite` | Every Bronze and Silver build. Its tables are made and updated by migrations, which run on their own. |
| `cases/<job>/macro/`, `macro.zip` | A MACRO case and its download |
| `cases/<job>/check.json`, `macro_check/` | The last check and its HTML reports |
| `jobs/<job>.json`, `jobs/<job>.log` | Each job's status and log |

**Start again from nothing.** Stop the API, delete `runs/prescenario-ui/`, and start the API
again. Input set 1 is made again from `inputs/` on the first page load.

**After pulling new code.** Restart the API. If the pull added a file in
`supply_side/prescenario/migrations/versions/`, the next build updates the database. If the
**3. Gold** page shows an error before that, run a build first.

## 6. Settings

All settings are environment variables. Set them in the terminal before `make api`, for
example `MACRO_REF=/data/ref make api`.

| Variable | Default | What it changes |
|---|---|---|
| `PRESCENARIO_UI_ROOT` | `runs/prescenario-ui` | Where input sets, the database, cases and jobs are kept |
| `MACROENERGY_DIR` | `MacroEnergy.jl` in the repository | A MacroEnergy.jl checkout you already have. It must contain the pinned commit. |
| `MACRO_DIAGNOSTICS_DIR` | `Macro_Diagnostics` in the repository | Where MACRO Diagnostics is |
| `MACRO_REF` | `../electricity_fiveZ_2076_csv_Ref_ap` | The reference case for **Run check** on the default case |
| `JULIA` | `julia` | The Julia program, if it is not on your `PATH` |
| `DB2_PORT` (make) | `8002` | The API's port: `make api DB2_PORT=8012` |
| `SCENARIO_API` (web app) | `http://127.0.0.1:8002` | Where the web app sends `/api/*`. Set it to match a changed port: `SCENARIO_API=http://127.0.0.1:8012 make ui` |

The API also creates the scenario side's empty databases (`supply_side/db2.sqlite`,
`supply_side/results.duckdb`) when it starts. The pre-scenario pages do not use them.

## 7. Who can reach it

The API listens on `127.0.0.1` only. The web app's development server listens on every
network interface (it prints a `Network:` address), so other computers on your network can
open your pages at port 3000.
There is no login. On a shared network, stop the web app when you are not using it, and do
not upload data that is not cleared for the team.

The pages run one job at a time for everyone who uses them. A second build, case or check
started while one runs is refused with the name of the running job.

## When something goes wrong

| Symptom | Cause and fix |
|---|---|
| The page loads but every table is empty, or shows a network error | The API is not running, or is on another port. Start `make api`, or set `SCENARIO_API` to its address. |
| `make api`: `address already in use` | Another API is running on port 8002. Stop it, or use another port (section 6). |
| A build fails with a git error about MacroEnergy.jl | The checkout does not have the pinned commit. Run `git -C MacroEnergy.jl fetch`. |
| **Run check**: `The check stopped (exit …)` | Open the check's log. `julia: not found`: install Julia or set `JULIA`. `Package … not found`: step 2.3 was not run, or `Macro_Diagnostics/` is not in the repository folder. |
| **Run check** on the default case cannot find the reference | Put it at `../electricity_fiveZ_2076_csv_Ref_ap`, or set `MACRO_REF` and restart the API. |
| `A job is already running` | Wait for it. Its log is in the build or case table. |
| A job shows `stopped: the server restarted` | The API stopped while the job ran. Start the job again. |
| An upload is refused | The message names the file, and for a schema error the line and column. See [Build a MACRO case](build-a-case.md#when-something-looks-wrong). |

## Where to go next

| You want to | Read |
|---|---|
| Use each page | [Build a MACRO case](build-a-case.md) |
| Run the pipeline without the pages | [Set up locally](set-up-locally.md) |
| Change the pipeline's code | [Developer](developer.md) |
| Deploy the pages to the server | [Maintainer](../maintainer.md#pre-scenario-pipeline) |

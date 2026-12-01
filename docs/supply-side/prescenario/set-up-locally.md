# Set up locally

This page takes you from a fresh machine to a MACRO case built by the pre-scenario pipeline on
your own computer. The minimum setup needs only Python and git, and it builds a complete case
from the files in the repository. Checking the case, using the web pages and solving the case
each add one more piece, so install only what your work needs.

## What you need

| Piece | Needed for | Where it comes from |
|---|---|---|
| git, and access to [`nzi-iitdelhi/supply-side`](https://github.com/nzi-iitdelhi/supply-side) | Everything | Your maintainer adds you to the organisation |
| Python 3.10 or newer, with [`uv`](https://docs.astral.sh/uv/) | Everything | `uv` installs the Python packages from `uv.lock` |
| MacroEnergy.jl (a git checkout) | Everything: Bronze reads MACRO's own default values from it | `make setup` clones it into `MacroEnergy.jl/` |
| The pipeline's input files | Everything | Already in the repository, in `inputs/` (about 1 MB). `inputs/README.md` lists each file and its source. |
| Julia 1.10 or newer | Checking a case, solving a case | <https://julialang.org/install/> |
| MACRO Diagnostics (`Macro_Diagnostics-0.1.2.zip`) | Checking a case | The team's shared folder. It is not in git. |
| The 5-region reference case (`electricity_fiveZ_2076_csv_Ref_ap`) | Checking a case against the reference; running the web app | The team's shared folder. It is not in git. |
| Node 20 or newer | The web pages | <https://nodejs.org/> |

You do not need the full PIER release, the NZI projection zip or the demand-side repository.
The pipeline reads only the copies in `inputs/`.

## 1. Build a case (Python only)

```bash
git clone git@github.com:nzi-iitdelhi/supply-side.git
cd supply-side
make setup            # installs the Python packages and clones MacroEnergy.jl (once, about 4 minutes)
make prescenario      # inputs -> Bronze -> Silver -> Gold, into runs/coal-example/ (under a minute)
make prescenario_test # the pre-scenario tests (about 4 minutes)
```

`make prescenario` ends by listing the fields where the case differs from the hand-made
reference case, for example costs that now come from the NZI projections. These lines are
expected and are not errors. The run succeeded if it printed `silver build` and made
`runs/coal-example/gold/macro/`.

`make prescenario` writes:

| Path | What |
|---|---|
| `runs/coal-example/prescenario.sqlite` | The Bronze and Silver builds. Each run adds one build; nothing is overwritten. |
| `runs/coal-example/gold/macro/` | The MACRO case, with `manifest.json` |
| `runs/coal-example/gold/macro.report.csv` | Each field of the case compared with the reference case: same, differs, gap or missing |

The database tables are made by migrations, and the pipeline applies them when it opens the
database. You do not run a migration step yourself.

**A MacroEnergy.jl checkout you already have.** Set `MACROENERGY_DIR` to its path before
`make setup` and `make prescenario`. The pipeline reads it at a pinned commit
(`MACRO_COMMIT` in `supply_side/prescenario/pipeline.py`), so your checkout must contain that
commit; `git fetch` it if it is old.

**Another output folder.** `make prescenario PRESCENARIO_OUT=runs/my-try` builds into a
different folder, with its own database.

## 2. Check the case (adds Julia)

`make macro_check` runs MACRO Diagnostics on the case. It reports the errors MACRO would stop
on, and the assets and nodes missing compared with the reference case.

1. Install Julia.
2. Unzip `Macro_Diagnostics-0.1.2.zip` into the repository folder, so that
   `supply-side/Macro_Diagnostics/Project.toml` exists. Git ignores this folder.
3. Install its packages, once:
   `julia --project=Macro_Diagnostics -e "using Pkg; Pkg.instantiate()"`.
4. Put the reference case next to the repository, at `../electricity_fiveZ_2076_csv_Ref_ap`,
   or give its path with `MACRO_REF=`.
5. Run `make macro_check`. The reports are written to `runs/coal-example/gold/macro_check/`.

To check for errors only, without the comparison, run `make macro_check MACRO_REF=`.

## 3. Use the web pages (adds Node)

The pre-scenario pages (Inputs, Bronze + Silver, Gold) are part of the supply-side app.

1. Copy the reference case to `data/electricity_fiveZ_2076_csv_Ref_ap_S1`, the folder that
   `data/reference.txt` names. Git ignores `data/`. The app's scenario side needs this base
   case; the pre-scenario pages do not read it.
2. Run `make run-local`. The first run copies the base case into `data/base-case/`, builds the
   scenario databases and installs the web packages, so it is slower.
3. Open <http://127.0.0.1:3000/prescenario>.

What the pages make is kept in `runs/prescenario-ui/`, separate from `runs/coal-example/`.
The **Run check** button uses the same Julia, `Macro_Diagnostics/` and reference case as step
2. [Build a MACRO case](build-a-case.md) explains each page.

## 4. Solve the case (adds a MACRO environment)

Gold writes a case folder; it does not solve it. To solve one, make a Julia environment with
MacroEnergy.jl and HiGHS, once (`docs/how_to_run/run-macro-with-highs.md` in the repository
has the same steps):

```bash
export MACRO_ENV=$HOME/macro-env
julia --project=$MACRO_ENV -e 'using Pkg; Pkg.develop(path="MacroEnergy.jl"); Pkg.add("HiGHS")'
```

Then run the case with the `run_HiGHS.jl` file that Gold copies into it:

```bash
julia --project=$MACRO_ENV runs/coal-example/gold/macro/run_HiGHS.jl
```

Results are written to `results_001/` in the case folder. `run_HiGHS.jl` needs HiGHS as a
package of the environment itself, so `Pkg.add("HiGHS")` is required even though
MacroEnergy.jl already uses it.

The full 2024 to 2076 case is large. Expect a long solve on a laptop.

## When something goes wrong

| Symptom | Cause and fix |
|---|---|
| `make setup` cannot clone MacroEnergy.jl | No access to github.com from your network. Clone it elsewhere and set `MACROENERGY_DIR`. |
| `make prescenario` stops with a git error about the MacroEnergy.jl commit | Your checkout is older than `MACRO_COMMIT`. Run `git -C MacroEnergy.jl fetch`. |
| `make macro_check`: `Package ... not found` | Step 2.3 was not run, or `Macro_Diagnostics/` is not in the repository folder. |
| `make macro_check` cannot find the reference case | Put it at `../electricity_fiveZ_2076_csv_Ref_ap`, or pass `MACRO_REF=path`. |
| `make run-local`: `reference case does not exist` | Step 3.1: the folder in `data/reference.txt` is missing. |
| `make run-local`: `port 8002 is already in use` | Another API is running. Stop it first. |
| The manifest says `dirty: true` | You built with uncommitted changes. That case cannot be made again from its manifest. Commit, then build the case you keep. |

## Where to go next

| You want to | Read |
|---|---|
| Understand what the pipeline does | [Pre-scenario pipeline](index.md) |
| Use the web pages | [Build a MACRO case](build-a-case.md) |
| Change the code | [Developer](developer.md) |

# Set up the pre-scenario UI

This page sets up the pre-scenario web pages on your own computer. With them you can upload
input files, build, and make and check MACRO cases in a browser. Follow the steps in order.
Everything you need is on this page.

The web pages have two parts, and you run both:

1. **The server** (Python). It does the work: it reads the inputs, builds, and makes and
   checks cases.
2. **The web pages** (Node.js). They show the work in your browser and send your requests
   to the server.

## What you need

| You need | Version | Why |
|---|---|---|
| git, and access to the `nzi-iitdelhi/supply-side` repository | any | To get the code. Ask your maintainer for access. |
| Python, with [uv](https://docs.astral.sh/uv/) | 3.10 or newer | Runs the server |
| Node.js | 20 or newer | Runs the web pages |
| Julia | 1.10 or newer | Only for the **Run check** button |
| `Macro_Diagnostics-0.1.2.zip` | 0.1.2 | Only for **Run check**. It is in the team's shared folder. |
| The folder `electricity_fiveZ_2076_csv_Ref_ap` | | Only for **Run check**. It is in the team's shared folder. |

You do not need to download PIER or any other input. The repository has the input files
already.

## Step 1. Get the code and install

Run these commands in a terminal:

```bash
git clone git@github.com:nzi-iitdelhi/supply-side.git
cd supply-side
make setup
cd web
npm install
cd ..
```

`make setup` takes about 4 minutes. `npm install` takes less than 1 minute.

## Step 2. Set up Run check (you can skip this)

Do this step only if you need the **Run check** button. All other parts of the pages work
without it.

1. Install Julia. Open a new terminal and run `julia --version` to make sure it works.
2. Unzip `Macro_Diagnostics-0.1.2.zip`. Inside, open the folder `Macro_Diagnostics-0.1.2`.
   Move the folder `Macro_Diagnostics` from there into your `supply-side` folder.
3. In the `supply-side` folder, run this command once. It takes about 5 minutes:

    ```bash
    julia --project=Macro_Diagnostics -e "using Pkg; Pkg.instantiate()"
    ```

4. Put the folder `electricity_fiveZ_2076_csv_Ref_ap` next to your `supply-side` folder,
   not inside it:

    ```text
    your-folder/
    ├── supply-side/
    └── electricity_fiveZ_2076_csv_Ref_ap/
    ```

## Step 3. Start the server and the web pages

Open two terminals. In both, go to the `supply-side` folder.

In the first terminal, start the server:

```bash
make api
```

Wait until it shows `Application startup complete.`

In the second terminal, start the web pages:

```bash
make ui
```

Wait until it shows `Ready`.

Open <http://localhost:3000/prescenario> in your browser. The first time, the page takes a
few seconds to load.

Keep both terminals open while you use the pages. To stop, press Ctrl-C in each terminal.

## Step 4. Make sure it works

Do these four checks in order:

| Check | What to do | What you see |
|---|---|---|
| 1 | Open the tab **1. Inputs** | Input set 1, with the note `repository inputs/` |
| 2 | Open **2. Bronze + Silver**. Choose **Nothing: full build** and input set 1. Start the build. | After about 1 minute, the build shows as done |
| 3 | Open **3. Gold**. Choose Silver build 1. Change nothing. Click **Build case**. | After about 20 seconds, a new row in **Cases** with **zip**, **settings** and **network** |
| 4 | Click **Run check** on that case (only if you did step 2) | After about 20 seconds: `0 errors, 0 assets, 0 nodes` |

If all checks pass, the setup is complete.

## Where your work is saved

The pages save everything in the folder `runs/prescenario-ui/` inside `supply-side`: the
uploaded inputs, the builds, the cases and the logs. Git does not track this folder.

To start again from nothing, stop the server, delete `runs/prescenario-ui/`, and start the
server again.

After you get new code with `git pull`, stop the server and start it again.

## Use other ports

The server uses port 8002 and the web pages use port 3000. If port 8002 is already in use,
start the server on another port, and tell the web pages where it is:

```bash
make api DB2_PORT=8012
```

```bash
SCENARIO_API=http://127.0.0.1:8012 make ui
```

## Use other folders

If a file is not in the place this page gives, tell the server where it is when you start
it. For example:

```bash
MACRO_REF=/path/to/electricity_fiveZ_2076_csv_Ref_ap make api
```

| Name | What it points to | Used if you do not set it |
|---|---|---|
| `MACRO_REF` | The folder `electricity_fiveZ_2076_csv_Ref_ap` | The folder next to `supply-side` |
| `MACRO_DIAGNOSTICS_DIR` | The folder `Macro_Diagnostics` | `supply-side/Macro_Diagnostics` |
| `MACROENERGY_DIR` | A MacroEnergy.jl repository (see [Use your own MacroEnergy.jl](#use-your-own-macroenergyjl)) | `supply-side/MacroEnergy.jl` |
| `JULIA` | The Julia program | `julia` |
| `PRESCENARIO_UI_ROOT` | Where the pages save your work | `supply-side/runs/prescenario-ui` |

## Use your own MacroEnergy.jl

`MACROENERGY_DIR` tells the pages which MacroEnergy.jl repository to use. By default it is
`supply-side/MacroEnergy.jl`, which `make setup` clones. Set it to use a repository you
already work in, for example one next to `supply-side`.

### What it changes

| Part of the pages | How it uses the repository |
|---|---|
| **Bronze + Silver** (a full build) | Reads MACRO's default values from the repository at one fixed commit (see below). Your own changes in the repository do not change them. |
| **Run check** | MACRO Diagnostics reads the repository as it is now, with your changes. |
| **Run in Gurobi** | Runs the case with the repository as it is now, with your changes. With `GUROBI_PROJECT` set, it uses the MacroEnergy.jl of that environment instead ([Set up Gurobi](set-up-gurobi.md#if-you-already-run-macro-with-gurobi)). |

### How to set it

1. In the `supply-side` folder, open `local.mk`. Create the file if it is not there. Git
   ignores it.
2. Add this line, with the path to your repository:

    ```
    MACROENERGY_DIR = /path/to/MacroEnergy.jl
    ```

    On Windows, write the path with forward slashes, for example `C:/work/MacroEnergy.jl`.

3. Make sure the repository has the fixed commit. Run this once, and again after you make a
   new clone:

    ```
    git -C /path/to/MacroEnergy.jl fetch
    ```

4. Stop the pages and start them again (`make run-local`, or `make api`). The server reads
   `MACROENERGY_DIR` only when it starts.

The repository must be a git clone of MacroEnergy.jl that has the commit the pipeline reads
the defaults at (`MACRO_COMMIT` in `supply_side/prescenario/pipeline.py`). The branch you have
checked out does not matter for Bronze + Silver. If the commit is missing, a full build stops
with an error that names the repository and says to run `git fetch`.

## Safety

There is no login. Other computers on your network can open the pages at port 3000 of
your computer. Stop the web pages when you do not use them, and do not upload data that is
not cleared for the team.

Only one build, case or check can run at a time, for all users of the pages.

## If something goes wrong

| What you see | What to do |
|---|---|
| The page opens, but the tables are empty or show an error | The server is not running. Start it with `make api`. |
| `address already in use` when you start the server | A server is already running. Stop it, or use another port (see above). |
| A build fails with an error about MacroEnergy.jl | Run `git -C <your MacroEnergy.jl> fetch` (by default `MacroEnergy.jl`), then build again. See [Use your own MacroEnergy.jl](#use-your-own-macroenergyjl). |
| **Run check** fails: `julia: not found` | Install Julia, then stop the server and start it again. |
| **Run check** fails: `Package … not found` | Do step 2 again. Make sure `supply-side/Macro_Diagnostics/Project.toml` exists. |
| **Run check** cannot find the reference case | Put `electricity_fiveZ_2076_csv_Ref_ap` next to `supply-side`, then start the server again. |
| `A job is already running` | Wait for it to finish. |
| A job shows `stopped: the server restarted` | The server stopped while the job ran. Start the job again. |
| An upload is refused | The message gives the file, and for a bad value, the line and column. Correct the file and upload it again. |

## Next

[Build a MACRO case](build-a-case.md) explains each page in full.

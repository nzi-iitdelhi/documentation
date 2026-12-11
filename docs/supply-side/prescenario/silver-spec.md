# Silver specification

Silver (NZI_Base_Silver) is the model-neutral layer of the pre-scenario pipeline. It holds one value for each parameter, technology, place, link, build year, year, season and hour of the day. All values use one vocabulary and base units. Each value keeps its source, how it got its value, and the build in which it last changed. Silver is made from one Bronze build, and every model translator (Gold) reads only from Silver. This page defines the tables, the rules that make a Silver build, how a translator reads it, and the contract a new translator must meet.

## Purpose and scope

1. **The goal of this page.** A developer who has not seen this code before can write a translator for a new model from this page alone. They do not need to ask the team, guess meanings from the source code, or copy the MACRO translator.
2. **The second goal.** A developer who changes how Silver is made knows the rules that Silver must keep.
3. For a short introduction, read [Silver at a glance](silver.md). For the list of parameters, read [Silver parameters](silver-parameters.md).
4. Paths on this page are under `supply_side/prescenario/` in the [supply-side](https://github.com/nzi-iitdelhi/supply-side) repository.
5. Bronze, the input files and the MACRO translator are out of scope. Read [Developer](developer.md) for those.

### Terms used on this page

| Term | Meaning |
|---|---|
| PIER | The India energy model whose data files (release 2.1) are the main source of Silver. It runs on the Rumi platform. |
| Rumi | The modelling platform PIER runs on. `gold/rumi.py` writes Rumi-format files. |
| NZI | The Net Zero India project. "NZI projections" are its cost and capacity projections to 2076. |
| MACRO, MacroEnergy.jl | The capacity expansion model that the first translator writes for, and its Julia package. |
| Translator | The code that writes one model's input files from Silver (one per model, in `gold/`). |
| Vintage | The build year of a plant. |
| Day slice | An hour of the day: `H00` to `H23`. |
| Workbook | The spreadsheets that made the first MACRO case by hand. A derived value's `step` names the workbook cell that its formula replaces. |
| Base case | The MACRO case that was made by hand. Gold is compared with it. |
| Hand fix | A correction to a source value, added by a migration. |

The [Glossary](../../reference/glossary.md) and [Nomenclature](../nomenclature.md#6-terminologies-for-pre-scenario-pipeline) define the other terms.

## 1. Rules

1. **One vocabulary.** Silver has one value table, `silver_NZI`, for every model. It does not have one table per model.
2. **Names.** A parameter name is a PIER name, a derived name (section 6), or the name of a model parameter that has no equivalent in Silver (rule 4).
3. **Model names stay in Gold.** If a model parameter means the same as a Silver parameter, its translator maps the name. The model's field names, asset types and commodity names are in `gold/<model>`.
4. **A model parameter with no Silver equivalent becomes a Silver row.** This holds also for a model's own defaults and settings, and also when only that model reads it. It comes into Bronze from a source file or from a migration, so it has a source and a history like any other value (section 9.3). The MACRO defaults (technology `ThermalPower`, source kind `macro default`) and the MACRO case settings (technology `MACRO`, source kind `macro case`) are such rows. A translator for another model does not read them.
5. **Base units.** Each value from a source is in the base unit of its dimension (section 5). A derived value is in the unit of its rule (section 6). Each row gives its unit, so a reader converts with `Lookup.number` and does not assume a unit.
6. **One value per key.** When two sources give a value for the same key, the source priority picks one (section 4.2).
7. **Silver reads only Bronze.** Gold reads only Silver. The one exception is the demand files, which go directly into the case (section 9.5).
8. **Gaps stay empty.** A value that Silver cannot give is stored as `NULL`. It is never stored as 0.
9. **Nothing is overwritten.** Each build is kept, and only its changes are stored (section 7).

## 2. Code

| File | What it does |
|---|---|
| `silver/models.py` | The tables (SQLAlchemy). A change to a table needs a migration in `migrations/versions/`. |
| `silver/schemas/nzi.py` | `COLUMNS`: the order of a row. `SilverRow`: the check of each `silver_NZI` row before a build is saved. `RANGES`: the allowed range of each parameter. |
| `silver/db_to_db.py` | DB_TO_DB: picks one Bronze value per key (`PRIORITY`, the technology lists). `expand` copies values down to states. |
| `silver/derive.py` | Converts to base units, and calculates the derived parameters (section 6). |
| `silver/repository.py` | `save`, `load`, `read`, `network`, `diff`, and `Lookup`, the reader for derive and Gold. |
| `silver/catalog.py` | Prints the parameters of a build: the tables of [Silver parameters](silver-parameters.md). |
| `common/history.py` | Change-only storage of builds (`KEYS`, `at`, `write`). |
| `common/units.py` | Units, dimensions and base units (`UNITS`, `BASE`, `convert`). |
| `common/levels.py` | Variable types (stock, flow, rate, uniform, label), and how a value moves between place levels. |
| `common/value_types.py` | Value types (`int`, `float`, `bool`, `text`), `parse`, and the range types. |
| `common/report.py` | The report row that every translator returns (`compare`, `FIELDS`). |
| `pipeline.py` | Runs every step. `TRANSLATORS` lists the translators. |

## 3. Tables

All Silver tables are in `prescenario.sqlite`, next to the Bronze tables. Each table except `silver_build` has a `build` column and a `removed` column (section 7).

### 3.1 `silver_build`

One row for each Silver build.

| Column | Type | Meaning |
|---|---|---|
| `id` | int | The build id. A higher id is a newer build. |
| `built_at` | text | The time of the build, ISO 8601, UTC. |
| `bronze_build` | int | The Bronze build that this build read. |
| `git_commit` | text | The short commit of the code that made the build. `unknown` if git was not available. |
| `actor` | text | The user who ran the build. |
| `parent` | int | The build that this build stores its changes against. `NULL` for the first build. |

### 3.2 `silver_NZI`

One row for each value. The key is `parameter, technology, location, to_location, vintage, year, season, day_slice`. The other columns are the value and its history. The table gives the columns in the order of the table and of `silver/schemas/nzi.py: COLUMNS`, with `build` first.

| Column | Type | Key | Meaning |
|---|---|---|---|
| `build` | int | | The build that stored this row. |
| `parameter` | text | yes | The Silver parameter name. |
| `technology` | text | yes | A PIER technology (`EG_COAL`), a carrier (`ELECTRICITY`, `NATGAS`), `ALL` for a value of no technology, `ThermalPower` for a MACRO default (keyed by MACRO asset type), or `MACRO` for a MACRO case setting. |
| `location` | text | yes | A place in `silver_places`, or `''` for no place. For a link, the place where the link starts. |
| `vintage` | int | yes | The build year of the plant. `NULL`: every build year. |
| `year` | int | yes | The year the value applies to. `NULL`: every year. |
| `season` | text | yes | A PIER season (section 8.4). `NULL`: every season. |
| `day_slice` | text | yes | A PIER day slice (section 8.4). `NULL`: every hour. |
| `value` | text | | The value as text. `NULL` is a gap. |
| `unit` | text | | The unit of the value: a base unit (section 5), or the unit of a derived rule (section 6). `''` for a name, a flag or a plain number (section 5). |
| `source_kind` | text | | The kind of the Bronze source that gave the value (section 4.2), or `derived` for a calculated value. |
| `source_id` | int | | The Bronze source (`bronze_sources.id`). `NULL` for a derived value. |
| `from_location` | text | | The place the source gave the value for. When a reader copies a value down to a state, this is the place it was copied from. |
| `origin` | text | | How the row got its value: `native`, `copied down` or `derived` (section 3.3). |
| `step` | text | | For a derived value: the workbook cell or script step that the formula replaces. `''` otherwise. |
| `inputs` | text | | For a derived value: the Silver parameters that the formula read, separated by spaces. `''` otherwise. |
| `type` | text | | How to read `value`: `int`, `float`, `bool` or `text`. |
| `to_location` | text | yes | For a link, the place where the link ends. `''` for a value that is not a link. |

Silver has no day type. A Bronze value with a day type other than empty or `ALLDAYS` stops the build, until a rule for it is added.

### 3.3 Origin

| `origin` | Stored in the table | Meaning |
|---|---|---|
| `native` | yes | A Bronze source gave the value for this key, at this place. |
| `derived` | yes | A formula in `silver/derive.py` calculated the value. |
| `copied down` | no | The value is stored at a region, the country or no place. `read` copies it to a state that has no value of its own (section 4.3). Only a reader sees this origin. |

### 3.4 Row checks

`silver/schemas/nzi.py: SilverRow` checks each row before `save` stores a build. The first bad row stops the build.

1. `location` and `to_location` are places in the build's `silver_places`, or `''`.
2. A `derived` row has a `step` and `inputs`, and no `source_id`.
3. A row that is not derived has a `source_id`.
4. The value is in the range of its parameter in `RANGES`: `Fraction` (0 to 1), `NonNeg` (0 or more), `Positive` (more than 0), or a bool.
5. No column other than those in section 3.2 is allowed.

The checks do not test that each key has only one row. DB_TO_DB gives one row per key. A derived rule that does not skip a key that a source gives (section 6, rule 1) could add a second row.

### 3.5 `silver_places`

The place tree of the build: a copy of the `bronze_locations` rows of the Bronze build that Silver read.

| Column | Meaning |
|---|---|
| `id` | The place: `INDIA`, `ER`, `WB` ... |
| `level` | `country`, `region` or `state`. |
| `parent` | The place that this place is in. `NULL` for the country. |

1. There is 1 country (`INDIA`), 5 regions (`ER`, `NER`, `NR`, `SR`, `WR`) and 25 states.
2. `''` (no place) is not a row in this table.

### 3.6 `silver_links`

One row for each distinct `(location, to_location, technology)` of the build's `silver_NZI` rows that have a `to_location`. For these rows, the technology is the carrier.

| Column | Meaning |
|---|---|
| `location` | Where the link starts. |
| `to_location` | Where the link ends. |
| `carrier` | What the link moves: `ELECTRICITY`, `THERMAL_COAL`, `NATGAS` ... |

1. A link has a direction. `NR -> ER` and `ER -> NR` are two links.
2. A link from a place to itself (`ER -> ER`) is movement inside that place, for example distribution.
3. A link is stored when any value names it, also when its capacity is 0 in every year. A reader that needs only the links with capacity must read `MaxTransit` in `silver_NZI`.

### 3.7 `silver_ports`

The carriers of each generator and storage technology, from the PIER columns `InputEC`, `OutputDEC` and `StoredEC`.

| Column | Meaning |
|---|---|
| `technology` | `EG_COAL`, `EG_SOLARGM`, `TWOHR_BATTERY` ... |
| `carrier` | `THERMAL_COAL`, `ELECTRICITY`, `SUNLIGHT` ... |
| `role` | `in` (`InputEC`), `out` (`OutputDEC`) or `stored` (`StoredEC`). |

1. A port has no place and no year. If Bronze gives two carriers for one technology and role, the build stops.
2. A port is a fact from the source. It is not an edge of a model. Each translator decides how a port becomes part of its model's graph.
3. `EmissionCarrier` is not a port. It stays a value in `silver_NZI`: it names the carrier whose emission factor a technology uses.

## 4. How a Silver build is made

`pipeline.py: silver_build` runs the steps in this order, on the latest Bronze build:

1. `db_to_db.db_to_db`: picks one Bronze value per key (4.1 to 4.4).
2. `db_to_db.places` and `db_to_db.ports`: read the place tree and the ports from Bronze.
3. `derive.derive`: converts each value to its base unit, then adds the derived values (section 6).
4. `repository.save`: checks each row (3.4), writes the network tables and stores the changes against the parent build (section 7).

### 4.1 Which technologies come in

Only the technologies in `silver/db_to_db.py: TECHNOLOGIES` come into Silver:

| List | Technologies |
|---|---|
| `THERMAL` | `EG_COAL`, `EG_BIOMASS`, `EG_CCGT`, `EG_OCGT`, `EG_PHWR`, `EG_SMR` |
| `VRE` | `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDON`, `EG_WINDOFF` |
| `HYDRO` | `EG_LH`, `EG_SH` |
| `STORAGE` | `TWOHR_BATTERY`, `FOURHR_BATTERY`, `SIXHR_BATTERY`, `PUMPED_STOR` |
| `FUELS` | `NATGAS`, `ATOMIC`, `BIOMASS`, `BIOMASS_WASTE`, `BIOGAS`, plus each carrier that a thermal generator burns or reads emissions from |
| `LINKS` | `ELECTRICITY` |
| Other | `ALL` (for example the rupee inflator), `ThermalPower` (MACRO defaults), `MACRO` (MACRO case settings) |

A new technology, or the name under which a new model keeps its own settings (section 9.3), must be in `TECHNOLOGIES`, or Silver does not read it.

### 4.2 Source priority

When two Bronze sources give a value for the same key, the source kind with the higher priority wins (`PRIORITY`, highest first):

| Rank | Source kind | Meaning |
|---|---|---|
| 1 | `hand fix` | A correction to a source value. |
| 2 | `projection` | The NZI cost and capacity projections. |
| 3 | `assumption` | A value that no file gives, added by a migration. |
| 4 | `macro case` | A MACRO case setting. |
| 5 | `PIER` | PIER 2.1. |
| 6 | `macro default` | A default from MacroEnergy.jl. |
| — | `derived` | A formula (section 6). Its rank matters only in `Lookup`, when a derived value and a base case copy are at different places (section 8.3). |
| 7 | `base case copy` | A value copied from the base case because no source gives it (`common/copies.py`). Any source replaces it. |

1. A Bronze column whose name differs from the Silver name is renamed first, through `SAME_AS` in its input file module. Priority can therefore choose between sources that name the same quantity in different ways.
2. The base case is not a source of values, with one exception: the `base case copy` rows, which have the lowest priority.

### 4.3 Places

Each value has a variable type in `bronze_variable_types` (`common/levels.py`):

| Type | Meaning | Copied down to a state | Combined into a region (`levels.aggregate`) |
|---|---|---|---|
| `stock` | An amount at a time, for example `LegacyCapacity` | no | sum |
| `flow` | An amount in a period, for example `RetCapacity` | no | sum |
| `rate` | A value per unit, for example `ConvEff` | yes | mean, weighted by the weight field |
| `uniform` | The same in every place | yes | must be equal |
| `label` | A name or flag | yes | must be equal |

1. A value is stored once, at the place the source gave it for. It is not stored once for each state.
2. `read` (and `expand`) copy a `rate`, `uniform` or `label` value down to each state that has no value of its own. The copy has origin `copied down`, and `from_location` is the place it came from.
3. A `stock` or `flow` is never copied down, because a copy in each state would count it many times. A state takes only its own value. A value given at a region or the country stays there.

### 4.4 Time

1. A key part that is `NULL` holds for every vintage, year, season or day slice.
2. `fallbacks(vintage, year, season, day_slice)` gives the keys a value can come from, in this order: the exact key first, then the key without the day slice, then without the season, then without both, then without the year, and so on. The vintage is the last part to be left out. A value with `(vintage, NULL year)` therefore comes before a value with `(NULL vintage, year)`.
3. **DB_TO_DB** collects, for each state and each key, every Bronze value that can hold for it: each fallback key, at the state, its region, the country or no place (for a `stock` or `flow`, at the state only). It takes the value with the highest source priority. Between values of the same priority, it takes the nearest place, then the first fallback key. A value of a higher priority with a `NULL` year therefore wins over a PIER value for the exact year.
4. **`Lookup`** works differently (section 8.3): at each place it takes the first fallback key that has a value, and only then compares the places by priority.

## 5. Units

`common/units.py` gives each unit a dimension and a size. A unit can be a ratio, written with ` / ` (numerator first), for example `Million Rupees / MW / year`.

| Dimension | Base unit | Other units |
|---|---|---|
| power | `MW` | `W`, `kW`, `GW` |
| energy | `MWh` | `GWh`, `PJ` |
| mass | `t` | `kg`, `kilotonne`, `MT` (million tonnes) |
| volume | `m3` | `BCM` (billion cubic metres) |
| money | `Million Rupees` | `Rupees` |
| length | `km` | |
| time | `year` | `hour` |
| no dimension | `fraction` | |

1. Each part of a unit is changed to its base unit. For example, `Million Rupees / GW / year` becomes `Million Rupees / MW / year`, and `PJ / MT` becomes `MWh / t`.
2. A converted value is stored as a `float`. Any other value keeps the type that Bronze gave it.
3. This section applies to values from a source. A derived value has the unit of its rule (section 6).
4. **No unit.** A number with unit `''` is a plain number: a ratio, a share or a count that the source gives with no unit (for example `AVTaxOHDom`). `Lookup.number` reads it as a `fraction`.
5. Units that are not a scale of a dimension stay as given (`KEEP`), for example `2024Rs per 2020Rs`.
6. `convert` stops with `ValueError` if the two units have different dimensions, for example `MW` and `MWh`.
7. **Currency year.** A currency year is not a unit, and Silver does not store it. The unit `Million Rupees` does not tell which year's rupees a value is in. What is known:
    1. PIER `FixedOM` is in 2020 rupees. The `FixedOMCost` rule changes it to 2024 rupees with `Inflator_2020Rs_to_2024Rs`.
    2. The link `OvernightCapex` is in 2024 rupees (its formula inflates the line costs to 2024). The thermal `OvernightCapex` is the NZI projection as given, and Silver does not record the currency year of the projection.
    3. `FuelPrice1`, `FuelPrice2` and `UnmetDemandPrice` use the PIER prices with no inflator, as the workbook does.
    4. For any other money value, the currency year is that of its source. Check the source before you mix it with a value from another source.

## 6. Derived values

A derived value is a quantity that any model needs, calculated from other Silver values. It replaces the model-free part of a workbook formula. The model part of the formula (field names, asset types, periods) stays in Gold.

1. **Which formulas fill only what no source gives.** The rules in `RULES`, `LEGACY_RULES` and `HYDRO_RULES`, the fuel values, and the storage `ChargeEfficiency` and `DischargeEfficiency` run only at a key that has no value yet. If a source (for example a projection) gives the value, the formula does not run. The other rules (`CumulativeMinCapacity`, `CumulativeMaxCapacity`, `AvailableUF`, `StorageDuration`, `MinStorageLevel`, the link `OvernightCapex` and `UnmetDemandPrice`) always run. No source gives these parameters today.
2. Each derived row has `origin` and `source_kind` `derived`, the `step` it replaces and the `inputs` it read.
3. **Gap or stop.** When an input is missing, a rule either gives a gap (`NULL`) or stops the build. A stop is a Python error (`TypeError` or `KeyError`) with no message about the rule. The last column of the table below tells which.

| Parameter | For | Formula | Unit | Missing input |
|---|---|---|---|---|
| `InServiceCapacity` | legacy fleet | `LegacyCapacity` less the `RetCapacity` from the legacy build year to the year before | MW | stops |
| `NetHeatRate` | thermal | `1 / (ConvEff × (1 − SelfCons))` | MWh / MWh | stops |
| `FixedOMCost` | thermal | `FixedOM` × `Inflator_2020Rs_to_2024Rs` | Million Rupees / MW / year | stops |
| `OvernightCapex` | thermal | The NZI projection. A build year before the first projection year reads the first projection year. | Million Rupees / MW | gap |
| `EmissionRate` | thermal | Emission factor / energy density of the fuel. The factor is the plant's own, else that of its fuel or its `EmissionCarrier`, for the year or the latest year before. For a gas, the factor is first changed from mass to volume. | t / MWh | gap if no factor; stops if no energy density or no fuel port |
| `VintageLifetime` | thermal | `Lifetime` of the build year (else of the next year) | year | gap |
| `CumulativeMinCapacity`, `CumulativeMaxCapacity` | generators, storage | `MinCapacity` or `MaxCapacity` added from 2024 to the year. A missing year counts as 0. A `-1` (no limit) in any year gives a gap. | MW | counts as 0 |
| `DischargeEfficiency` | hydro | `1 − SelfCons` | fraction | stops |
| `AvailableUF` | generators | From `MaxUF`, by the first rule that applies: flat, cap, less `SelfCons`, or as given | fraction | stops if no `MaxUF`; as given if no `SelfCons` |
| `StorageDuration` | storage | `1 / MaxDischargeRate` | hour | gap |
| `MinStorageLevel` | storage | `1 − DepthOfDischarge` | fraction | gap |
| `ChargeEfficiency`, `DischargeEfficiency` | storage | Square root of the round-trip `Efficiency` | fraction | gap |
| `OvernightCapex` | electricity links | Line cost per km × distance, and the substation costs, in 2024 rupees per MW | Million Rupees / MW | gap if no distance; stops if a `Tx*` constant is missing |
| `FuelPrice1`, `FuelPrice2` | fuels | Domestic or import price with taxes, per MWh | Million Rupees / MWh | gap |
| `FuelSupplyMax1` | fuels | Most domestic production × (1 − `NonEnergyShare`), in MWh | MWh | gap |
| `FuelSupplyMax2` | fuels | Most import, in MWh | MWh | gap |
| `UnmetDemandPrice` | fuels, coal | `UnmetDemandValue / DomEnergyDensity` | Million Rupees / MWh | gap |

### 6.1 Where a rule goes

| Rule table or function in `silver/derive.py` | Runs for | Signature |
|---|---|---|
| `RULES` | `THERMAL` only, at each build year | `(p, state, vintage, year)` |
| `LEGACY_RULES` | the legacy fleet of every generator that has `LegacyCapacity` and `LegacyVintage`, in each year | `(p, state, vintage, year)` |
| `HYDRO_RULES` | `HYDRO` only | `(p, state, vintage, year)` |
| `BOUNDS` | every generator and storage technology, in each year that has `MaxCapacity` | `(p, state, None, year)` |
| `availability` | the `AVAILABILITY` generators | its own loop over the `MaxUF` rows |
| `storage`, `links`, `fuel`, `unmet` | storage, electricity links, fuels, unmet demand | their own functions |

To add a derived value for thermal generators, add `{parameter: (function, base unit, step)}` to `RULES`. The function reads other values with `p.number(...)` (section 8.3). A rule in `RULES` does not run for any other technology. A derived value for another technology needs a new rule table or function, called from `_derive`.

## 7. Builds and history

`common/history.py` stores each build as a type 2 slowly changing dimension, keyed by build and not by time. This means that a build stores only the rows that changed, and that each earlier build can still be read.

1. Each build names its parent. Builds therefore form a tree, like commits in git.
2. A build stores a row only when the row is new, or when one of its other columns differs from the parent's row with the same key (`KEYS`). A change to the source, the unit or the origin is a change, also when the value is the same.
3. A key that the parent has and the build does not have is stored as a removal marker (`removed` = 1).
4. To read build N, take the rows of N and its ancestors. For each key, keep the row of the newest build, and drop it if it is a removal marker. `history.at(db, table, N)` gives this as a SQL subquery.
5. Two builds made from the same parent do not see the changes of each other.
6. `repository.diff(db, old, new)` gives the values added, removed and changed between two builds. It compares the key, `unit`, `source_kind`, `origin` and `value`. A value from a different source kind shows as removed and added. A change of `source_id`, `from_location`, `step`, `inputs` or `type` alone is not shown. The "View changes" page of the UI shows this diff.
7. The variable types (`load()["variable_types"]`) and the copy-down in `read` use the current `bronze_variable_types`, not a copy kept with the build. An old build is read with today's variable types.

## 8. Reading Silver from a translator

### 8.1 Get a Silver build

1. Set up the repository and make a build, as in [Set up locally](set-up-locally.md):

    ```bash
    make setup        # once
    make prescenario  # inputs -> Bronze -> Silver -> Gold, into runs/coal-example/
    ```

    The database is `runs/coal-example/prescenario.sqlite`. The UI ([Set up the UI](set-up-the-ui.md)) keeps its own database at `runs/prescenario-ui/prescenario.sqlite`.

2. List the builds, newest last:

    ```bash
    sqlite3 runs/coal-example/prescenario.sqlite \
      "SELECT id, parent, built_at, bronze_build, git_commit FROM silver_build"
    ```

3. Load one:

    ```python
    from supply_side.prescenario.silver import repository as silver_store

    db = silver_store.connect("runs/coal-example/prescenario.sqlite")
    silver = silver_store.load(db)          # the latest build
    # silver = silver_store.load(db, 3)     # or build 3
    db.close()
    ```

`connect` applies any migration that the database does not have yet before it returns. Opening a database can therefore change it. Use a copy if the database must stay as it is.

### 8.2 `load`

`silver/repository.py: load(db, build_id=None)` gives a dict. With no build id, it reads the latest build.

| Key | What it holds |
|---|---|
| `NZI` | The `silver_NZI` rows (`read`), as tuples in the order of `silver/schemas/nzi.py: COLUMNS` (section 3.2 without `build`). Use `dict(zip(COLUMNS, row))` to read a row by name. Rows at a state include the values copied down to it. Rows at a region, the country or no place are also kept. |
| `variable_types` | `{(table, name): (type, weight)}` from `bronze_variable_types` |
| `places` | `{id: (level, parent)}` |
| `links` | `[(location, to_location, carrier)]` |
| `ports` | `[(technology, carrier, role)]` |

### 8.3 `Lookup`

`Lookup(rows, technology)` finds a value by its key and applies the rules of section 4.4. `rows` must be `load()["NZI"]`. `technology` is the default for each call; give `None` to name the technology in each call.

| Method | Returns |
|---|---|
| `get(parameter, technology=None, state=, vintage=, year=, season=, day_slice=, to=)` | `(value, unit)` as text, or `(None, None)` |
| `number(parameter, technology=None, unit="fraction", ...)` | The value converted to `unit` as a `float`, or `None` for a gap |
| `origin(parameter, ...)` | `(origin, from_location)` of the value that `get` returns |
| `vintages(parameter, technology=None)` | The build years that have a value |

1. **`state`** is the place to read at: a state, a region or the country. `Lookup` looks at that place and at no place (`''`). It does not look at the parents of the place, so it needs the copied-down rows that `read` adds. With no `state`, only values with no place match.
2. Between the place and `''`, the source priority decides, then the place itself.
3. **`number`**:
    1. A gap gives `None`.
    2. A value with no unit is a plain number. Read it with the default unit, `fraction`.
    3. A value whose unit has another dimension than `unit` raises `ValueError`. For example, `number("LegacyCapacity")` raises, because `LegacyCapacity` is in MW. Use `number("LegacyCapacity", unit="MW")`.
    4. A value of type `text` or `bool` raises `SchemaError`. Read it with `get`.
4. **The shared index.** `Lookup` builds an index of `rows` once, and keeps it in memory for every `Lookup` on the same list. The index can use gigabytes. Call `Lookup.forget()` in a `finally` when the translator is done. Do not change `rows` after the first `Lookup` on it: the index does not see the change.
5. `Lookup` records each parameter it reads in `read`. A translator can clear it and read it to record the inputs of a value.

### 8.4 Time and places

| Key part | Values in a build today |
|---|---|
| `year` | PIER: 2021 to 2041. NZI projections: 2024 to 2076. Generator values: 2024 to 2041. |
| `vintage` | 2023 to 2076 |
| `season` | 12 months: `S01Apr`, `S02May`, `S03Jun`, `S04Jul`, `S05Aug`, `S06Sep`, `S07Oct`, `S08Nov`, `S09Dec`, `S10Jan`, `S11Feb`, `S12Mar` |
| `day_slice` | 24 hours: `H00` to `H23` |
| place | 1 country, 5 regions, 25 states (section 3.5) |

1. Silver gives a value only for the years its source gives. Silver does not make periods.
2. A model year after the last year of a parameter needs a rule in the translator. The MACRO translator reads the last year that the parameter has. For example, the electricity links read `MaxTransit` at `min(year, last)`. Choose and document the rule for your model.
3. The run of [Silver parameters](silver-parameters.md) shows, for each parameter, which key parts it uses.

### 8.5 Reading values

1. **Gaps.** `None` is a gap. Do not write it as 0. Decide in the translator what the model needs: leave the field empty, skip the row, or stop.
2. **No limit.** `-1` means "no limit" for `MaxCapacity` and `MaxTransit`. A sum or a conversion must not treat it as a number.
3. **Booleans.** A `bool` value is stored as the text `true` or `false`. Read it with `common/value_types.py: parse(value, type)`.
4. **Text.** Names and labels are `text`. Read them with `get`.
5. **Types.** Use the `type` column, not the look of the value, to read it: `parse(row[7], row[15])`.

### 8.6 Example row

A derived value in the state `WB`, and the native value it read, from one Silver build:

| Column | `NetHeatRate` | `ConvEff` |
|---|---|---|
| `technology` | `EG_COAL` | `EG_COAL` |
| `location` | `WB` | `ER` |
| `vintage`, `year` | 2023, 2024 | 2023, 2024 |
| `value` | `2.948937074018956` | `0.366402199` |
| `unit` | `MWh / MWh` | `fraction` |
| `source_kind`, `source_id` | `derived`, `NULL` | `PIER`, 5 |
| `origin` | `derived` | `native` |
| `step` | `3_Translator_Assets C77` | `''` |
| `inputs` | `ConvEff SelfCons` | `''` |

1. `ConvEff` is stored once, at the region `ER`. `WB` is a state in `ER`, so `read` gives `WB` a copy with origin `copied down` and `from_location` `ER`.
2. `NetHeatRate` is calculated for each state, from the values that the state reads.

## 9. Adding a model

### 9.1 Translator contract

1. **Where.** `gold/<model>.py`, or `gold/<model>/` with `translate` in its `__init__.py`.
2. **Signature.** `translate(silver, dest, **extra) -> list[dict]`. `silver` is the dict from `load`. `dest` is the folder to write the model's files into. The translator creates it (`mkdir(parents=True, exist_ok=True)`): `pipeline.run` does not, and it then writes `manifest.json` into it. `extra` holds options of your own, with defaults.
3. **Return value.** A list of report rows, each made with `common/report.py: compare(file, id, field, gold, existing)`. A row compares one value that the translator wrote (`gold`) with the value in a known input of the model (`existing`). `pipeline.run` writes the rows to `gold/<model>.report.csv`. Give `...` as `gold` for a field that the translator does not write, and `None` for a gap.
4. **Registration.** Add the translator to `pipeline.py: TRANSLATORS`. `python -m supply_side.prescenario <dest> --models <model>` then runs it, and `pipeline.run` writes `manifest.json` (the commit and the Bronze and Silver builds) next to its files.
5. **Reading.** Read Silver only through `silver` and `Lookup`. Call `Lookup.forget()` in a `finally`.
6. **Checks.** Check every output row against a schema in `gold/schemas/<model>.py` (`common/value_types.py: validate`) before any file is written. A bad row raises `SchemaError`, and no file is written.

### 9.2 The reference translator

`gold/rumi.py` is the smallest translator that meets the contract. It writes `ECT_LegacyCapacity.csv` from `LegacyCapacity`, in GW:

```python
def translate(silver, dest, pier_default_data=PIER_DEFAULT_DATA) -> list[dict]:
    dest = Path(dest)
    places = silver["places"]  # id -> (level, parent)
    try:
        lookup = Lookup(silver["NZI"], TECH)
        rows = []
        for state in sorted(p for p, (level, _) in places.items() if level == "state"):
            gw = lookup.number("LegacyCapacity", state=state, unit="GW")
            if gw is None:  # a gap: no legacy coal in this state
                continue
            region = places[state][1]
            rows.append((places[region][1], region, state, TECH, compare.text(gw)))
    finally:
        Lookup.forget()
    rows.sort()
    for row in rows:  # every row checked before the file is opened
        validate(LegacyCapacityRow, dict(zip(HEADER, row)), f"{LEGACY} {row[2]}")
    # ... write the file, then return one compare() row per value
```

It reads `PIER Default Data` only to fill the `existing` column of its report.

### 9.3 A model field with no Silver equivalent

1. If a source file gives it, add the file to Bronze ([Add an input file](add-an-input-file.md)). Silver then reads it under its own name.
2. If it is a calculation from Silver values that any model can use, add a derived rule (section 6.1).
3. If it is a choice of the model (a default or a setting), add it as a `bronze_nzi_base` row in a new migration, with source kind `assumption` and the model's name as the technology. Add that name to `TECHNOLOGIES` (section 4.1). The MACRO case settings are `bronze_nzi_base` rows in the same way, with their own source kind, `macro case`.
4. A value that changes the model's results belongs in Silver, not in the translator's code: a value in Silver has a source and a history, and a value in code has neither. The translator's code keeps only how it writes the model: names, file layout, and choices of the case such as the number of regions (the MACRO translator's `CASE`).

### 9.4 Regions and periods

1. Make regions and periods in the translator, not in Silver.
2. `levels.regions(places, count)` gives `{state: region}` for MACRO's 5 or 25 regions only. For another grouping, make the `{state: group}` map in the translator.
3. `levels.aggregate(by_state, places, kinds)` combines `{(state, year): {field: value}}` into `{(group, year): {field: value}}`. Here `places` is the `{state: group}` map, not `load()["places"]`. `kinds` is `{field: (type, weight field)}`: take each Silver parameter's entry from `load()["variable_types"][("NZI", parameter)]`, and key it by your field name. A gap in any state makes the group's value a gap.

### 9.5 Demand

Demand is the one input that does not come through Silver. The files are in `inputs/demand/<CARRIER>/<CARRIER>_<year>.csv`: one column for each region (`<CARRIER>_demand_<region>`), and one row for each hour of the representative days (12 days × 24 hours = 288 rows today), as the MACRO case reads them. A translator copies or reshapes them into the model's demand files. The MACRO translator copies them (`translate(..., demand=)`).

### 9.6 Test it

1. Add a test to `tests/prescenario/test_prescenario.py`. The test class `CoalPipelineTests` makes one Bronze and Silver build in `setUpClass`, and calls `macro.translate` and `rumi.translate` on it by name. Add a call to your translator there, and a test that checks its report rows, as `test_rumi_puts_silver_back_in_pier_units` does.
2. Run `make prescenario_test`.
3. Compare the output with a known case of the model, through the report rows.

## 10. What stays stable

A translator can depend on:

1. The parameter names, units and key parts of a parameter, as [Silver parameters](silver-parameters.md) gives them. A change to them is a change to the pipeline, and is shown in the build diff (section 7).
2. The meaning of the columns in section 3.2.
3. `load`, `Lookup` and their methods, as in section 8.

A translator must not depend on:

1. The position of a column in a row. A new column can be added. Read a row with `dict(zip(COLUMNS, row))`, or through `Lookup`.
2. Which source gives a value. Priority can change it from one build to the next.
3. The ids of builds or sources.

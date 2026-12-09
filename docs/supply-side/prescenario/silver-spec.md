# Silver specification

Silver (NZI_Base_Silver) is the model-neutral layer of the pre-scenario pipeline. It holds one value for each parameter, technology, place, link, build year, year, season and hour of the day. All values use one vocabulary and base units. Each value keeps its source, how it got its value and the build in which it last changed. Silver is made from one Bronze build, and every model translator (Gold) reads only from Silver. This page defines the tables, the columns, the rules that make a Silver build, and how a translator reads it.

## Purpose and scope

1. This page is the reference for a person who builds or changes a model translator, or who changes how Silver is made.
2. For a short introduction, read [Silver at a glance](silver.md).
3. Paths on this page are under `supply_side/prescenario/` in the supply-side repository.
4. Bronze, the input files and the MACRO translator are out of scope. Read [Developer](developer.md) for those.

## 1. Rules

1. **One vocabulary.** Silver has one value table, `silver_NZI`, for every model. It does not have one table per model.
2. **Names.** A parameter name is a PIER name, a derived name (section 6) or the name of a model parameter that has no equivalent in Silver.
3. **Model names stay in Gold.** If a model parameter means the same as a Silver parameter, its translator maps the name. The model's field names, asset types and commodity names are in `gold/<model>`.

    NOTE: There is one exception today. MACRO defaults (technology `ThermalPower`, source kind `macro default`) and MACRO case settings (technology `MACRO`, source kind `macro case`) are rows in Silver. They come into Bronze from MacroEnergy.jl and from migrations, so they have a source and a history like any other value. A translator for another model does not read them.
4. **Base units.** Each value from a source is in the base unit of its dimension (section 5). A derived value is in the unit of its rule (section 6). This is a base unit for every rule except `StorageDuration`, which is in `hour`. Each row gives its unit, so a reader converts with `Lookup.number` and does not assume a unit.
5. **One value per key.** When two sources give the same value, the source priority picks one (section 4.2).
6. **Silver reads only Bronze.** Gold reads only Silver. The one exception is the demand files, which go directly into the case.
7. **Gaps stay empty.** A value that Silver cannot give is stored as `NULL`. It is never stored as 0.
8. **Nothing is overwritten.** Each build is kept, and only its changes are stored (section 7).

## 2. Code

| File | What it does |
|---|---|
| `silver/models.py` | The tables (SQLAlchemy). A change to a table needs a migration in `migrations/versions/`. |
| `silver/schemas/nzi.py` | `SilverRow`: the check of each `silver_NZI` row before a build is saved. `RANGES`: the allowed range of each parameter. |
| `silver/db_to_db.py` | DB_TO_DB: picks one Bronze value per key (`PRIORITY`, the technology lists). `expand` copies values down to states. |
| `silver/derive.py` | Converts to base units, and calculates the derived parameters (`RULES` and the other rule tables). |
| `silver/repository.py` | `save`, `load`, `read`, `network`, `diff`, and `Lookup`, the reader for derive and Gold. |
| `common/history.py` | Change-only storage of builds (`KEYS`, `at`, `write`). |
| `common/units.py` | Units, dimensions and base units (`UNITS`, `BASE`, `convert`). |
| `common/levels.py` | Variable types (stock, flow, rate, uniform, label) and how a value moves between place levels. |
| `common/value_types.py` | Value types (`int`, `float`, `bool`, `text`) and the range types. |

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
| `technology` | text | yes | A PIER technology (`EG_COAL`), a carrier (`ELECTRICITY`, `NATGAS`), `ALL` for a value of no technology, `ThermalPower` for a value of every thermal generator, or `MACRO` for a MACRO case setting. |
| `location` | text | yes | A place in `silver_places`, or `''` for no place. For a link, the place where the link starts. |
| `vintage` | int | yes | The build year of the plant. `NULL`: every build year. |
| `year` | int | yes | The year the value applies to. `NULL`: every year. |
| `season` | text | yes | A PIER season (`S01Apr` ...). `NULL`: every season. |
| `day_slice` | text | yes | A PIER day slice (`H00` ...). `NULL`: every hour. |
| `value` | text | | The value as text. `NULL` is a gap. |
| `unit` | text | | The unit of the value: a base unit (section 5), or the unit of a derived rule (section 6). `''` for a name, a flag or a value with no unit. |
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

### 3.5 `silver_places`

The place tree of the build: a copy of the `bronze_locations` rows of the Bronze build that Silver read.

| Column | Meaning |
|---|---|
| `id` | The place: `INDIA`, `ER`, `AP` ... |
| `level` | `country`, `region` or `state`. |
| `parent` | The place that this place is in. `NULL` for the country. |

`''` (no place) is not a row in this table.

### 3.6 `silver_links`

One row for each distinct `(location, to_location, technology)` of the build's `silver_NZI` rows that have a `to_location`. For these rows, the technology is the carrier.

| Column | Meaning |
|---|---|
| `location` | Where the link starts. |
| `to_location` | Where the link ends. |
| `carrier` | What the link moves: `ELECTRICITY`, `THERMAL_COAL`, `NATGAS` ... |

1. A link has a direction. `NR -> ER` and `ER -> NR` are two links.
2. A link from a place to itself (`ER -> ER`) is movement inside that place, for example distribution.
3. A link is stored when any value names it, also when its capacity is 0 in every year. A reader that needs only the links with capacity must read `MaxTransit` in `silver_NZI`. The MACRO translator writes an electricity link only where `MaxTransit` gives one (`gold/macro/assets/links.py`).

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

`pipeline.py` runs the steps in this order, on the latest Bronze build:

1. `db_to_db.db_to_db`: picks one Bronze value per key (4.1 to 4.4).
2. `db_to_db.places` and `db_to_db.ports`: read the place tree and the ports from Bronze.
3. `derive.derive`: converts each value to its base unit, then adds the derived values (section 6).
4. `repository.save`: checks each row (3.4), writes the network tables and stores the changes against the parent build (section 7).

### 4.1 Which technologies come in

Only these technologies come into Silver (`silver/db_to_db.py`):

| List | Technologies |
|---|---|
| `THERMAL` | `EG_COAL`, `EG_BIOMASS`, `EG_CCGT`, `EG_OCGT`, `EG_PHWR`, `EG_SMR` |
| `VRE` | `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDON`, `EG_WINDOFF` |
| `HYDRO` | `EG_LH`, `EG_SH` |
| `STORAGE` | `TWOHR_BATTERY`, `FOURHR_BATTERY`, `SIXHR_BATTERY`, `PUMPED_STOR` |
| `FUELS` | `NATGAS`, `ATOMIC`, `BIOMASS`, `BIOMASS_WASTE`, `BIOGAS`, plus each carrier that a thermal generator burns or reads emissions from |
| `LINKS` | `ELECTRICITY` |
| Other | `ALL` (for example the rupee inflator), `ThermalPower` (MACRO defaults), `MACRO` (MACRO case settings) |

A new technology must be in one of these lists, or Silver does not read it.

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
| — | `derived` | A formula. It runs only at a key that has no value. Its rank matters only in `Lookup`, when a derived value and a base case copy are at different places (section 8.2). |
| 7 | `base case copy` | A value copied from the base case because no source gives it. Any source replaces it. A formula does not run at a key that has a copy. |

A Bronze column whose name differs from the Silver name is renamed first, through `SAME_AS` in its input file module. Priority can therefore choose between sources that name the same quantity in different ways.

### 4.3 Places

Each value has a variable type in `bronze_variable_types` (`common/levels.py`):

| Type | Meaning | Copied down to a state | Combined into a region |
|---|---|---|---|
| `stock` | An amount at a time, for example `LegacyCapacity` | no | sum |
| `flow` | An amount in a period, for example `RetCapacity` | no | sum |
| `rate` | A value per unit, for example `ConvEff` | yes | mean, weighted by the weight field |
| `uniform` | The same in every place | yes | must be equal |
| `label` | A name or flag | yes | must be equal |

1. For a state, DB_TO_DB looks for a value at the state, then at its region, then at the country, then at no place. The source priority decides first, then the nearest place.
2. A value is stored once, at the place the source gave it for. It is not stored once for each state.
3. `read` (and `expand`) copy a `rate`, `uniform` or `label` value down to each state that has no value of its own. The copy has origin `copied down`, and `from_location` is the place it came from.
4. A `stock` or `flow` is never copied down, because a copy in each state would count it many times. A state takes only its own value. A value given at a region or the country stays there.
5. A translator that makes regions from states uses `levels.aggregate`. It uses the variable types in the last column. A gap in any state makes the region's value a gap.

### 4.4 Time

1. A key part that is `NULL` holds for every vintage, year, season or day slice.
2. For a key, DB_TO_DB and `Lookup` look for the exact match first. Then they look for the matches with `NULL` parts (`fallbacks`).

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
3. Section 5 applies to values from a source. A derived value has the unit of its rule (section 6).
4. A currency year is not a unit. The change from 2020 rupees to 2024 rupees is a formula, with the inflator from Bronze. Derived money values are in 2024 rupees.
5. Units that are not a scale of a dimension stay as given (`KEEP`), for example `2024Rs per 2020Rs`.
6. `convert` stops with an error if the two units have different dimensions, for example `MW` and `MWh`.

## 6. Derived values

A derived value is a quantity that any model needs, calculated from other Silver values. It replaces the model-free part of a workbook formula. The model part of the formula (field names, asset types, periods) stays in Gold.

1. A formula runs only at a key that has no value yet. If a projection gives the value, the formula does not run.
2. Each derived row has `origin` and `source_kind` `derived`, the `step` it replaces and the `inputs` it read.
3. Some rules give a gap (`NULL`) when an input is missing: `OvernightCapex`, `EmissionRate`, the capacity bounds, the storage, fuel and unmet demand values, and link costs. The other rules (for example `NetHeatRate` and `InServiceCapacity`) need all their inputs. A missing input stops the build.

| Parameter | For | Formula | Unit |
|---|---|---|---|
| `InServiceCapacity` | legacy fleet | `LegacyCapacity` less the `RetCapacity` before the year | MW |
| `NetHeatRate` | thermal | `1 / (ConvEff × (1 − SelfCons))` | MWh / MWh |
| `FixedOMCost` | thermal | `FixedOM` × the 2020 to 2024 rupee inflator | Million Rupees / MW / year |
| `OvernightCapex` | thermal | The NZI projection. A build year before the first projection year reads the first projection year. | Million Rupees / MW |
| `EmissionRate` | thermal | Emission factor / energy density of the fuel. For a gas, the factor is first changed from mass to volume. | t / MWh |
| `VintageLifetime` | thermal | `Lifetime` of the build year | year |
| `CumulativeMinCapacity`, `CumulativeMaxCapacity` | generators, storage | `MinCapacity` or `MaxCapacity` added from 2024 to the year. A `-1` (no limit) gives a gap. | MW |
| `DischargeEfficiency` | hydro | `1 − SelfCons` | fraction |
| `AvailableUF` | generators | From `MaxUF`, by the first rule that applies: flat, cap, less `SelfCons`, or as given | fraction |
| `StorageDuration` | storage | `1 / MaxDischargeRate` | hour |
| `MinStorageLevel` | storage | `1 − DepthOfDischarge` | fraction |
| `ChargeEfficiency`, `DischargeEfficiency` | storage | Square root of the round-trip `Efficiency` | fraction |
| `OvernightCapex` | electricity links | Line cost per km × distance, and the substation costs, in 2024 rupees per MW | Million Rupees / MW |
| `FuelPrice1`, `FuelPrice2` | fuels | Domestic or import price with taxes, per MWh | Million Rupees / MWh |
| `FuelSupplyMax1`, `FuelSupplyMax2` | fuels | Most domestic production or import, in MWh | MWh |
| `UnmetDemandPrice` | fuels, coal | `UnmetDemandValue / DomEnergyDensity` | Million Rupees / MWh |

To add a derived value, add a rule to `RULES` (or the other rule tables) in `silver/derive.py`: `{parameter: (function, base unit, step)}`. The function takes `(p, state, vintage, year)` and reads other values with `p.number(...)`.

## 7. Builds and history

`common/history.py` stores each build as a type 2 slowly changing dimension, keyed by build and not by time.

1. Each build names its parent. Builds therefore form a tree, like commits in git.
2. A build stores a row only when the row is new, or when one of its other columns differs from the parent's row with the same key (`KEYS`). A change to the source, the unit or the origin is a change, also when the value is the same.
3. A key that the parent has and the build does not have is stored as a removal marker (`removed` = 1).
4. To read build N, take the rows of N and its ancestors. For each key, keep the row of the newest build, and drop it if it is a removal marker. `history.at(db, table, N)` gives this as a SQL subquery.
5. Two builds made from the same parent do not see the changes of each other.
6. `repository.diff(db, old, new)` gives the values added, removed and changed between two builds. A value that comes from a different source shows as removed and added. The "View changes" page shows this diff.

## 8. Reading Silver from a translator

### 8.1 `load`

`silver/repository.py: load(db, build_id=None)` gives a dict. With no build id, it reads the latest build.

| Key | What it holds |
|---|---|
| `NZI` | The `silver_NZI` rows (`read`), as tuples in the order of `silver/schemas/nzi.py: COLUMNS` (section 3.2 without `build`). Use `dict(zip(COLUMNS, row))` to read a row by name. Rows at a state include the values copied down to it. Rows at a region, the country or no place are also kept. |
| `variable_types` | `{(table, name): (type, weight)}` from `bronze_variable_types` |
| `places` | `{id: (level, parent)}` |
| `links` | `[(location, to_location, carrier)]` |
| `ports` | `[(technology, carrier, role)]` |

### 8.2 `Lookup`

`Lookup(rows, technology)` finds a value by its key and applies the rules of sections 4.3 and 4.4.

| Method | Returns |
|---|---|
| `get(parameter, technology=None, state=, vintage=, year=, season=, day_slice=, to=)` | `(value, unit)` as text, or `(None, None)` |
| `number(parameter, technology=None, unit="fraction", ...)` | The value converted to `unit`, or `None` for a gap. An error if the value is not a number. |
| `origin(parameter, ...)` | `(origin, from_location)` of the value that `get` returns |
| `vintages(parameter, technology=None)` | The build years that have a value |

1. `state` can be a state, a region or the country.
2. A value with no place (`''`) holds for every place. Between the place and `''`, the source priority decides, then the place itself.
3. `Lookup` records each parameter it reads in `read`. A translator can use this to record the inputs of a value.

### 8.3 Example row

A derived value and the native value it read, from one Silver build:

| Column | `NetHeatRate` | `ConvEff` |
|---|---|---|
| `technology` | `EG_COAL` | `EG_COAL` |
| `location` | `UP` | `ER` |
| `vintage`, `year` | 2023, 2024 | 2023, 2024 |
| `value` | `2.948937074018956` | `0.366402199` |
| `unit` | `MWh / MWh` | `fraction` |
| `source_kind`, `source_id` | `derived`, `NULL` | `PIER`, 5 |
| `origin` | `derived` | `native` |
| `step` | `3_Translator_Assets C77` | `''` |
| `inputs` | `ConvEff SelfCons` | `''` |

`ConvEff` is given for the region `ER`. When `UP` reads it, it comes back with origin `copied down` and `from_location` `ER`.

## 9. Adding a model

1. Write a translator in `gold/<model>.py` or `gold/<model>/`. Give it the Silver build from `load`.
2. Map each model field to a Silver parameter in the translator. If a model field has no Silver equivalent:
   1. If a source gives it, add its file to Bronze ([Add an input file](add-an-input-file.md)). Silver then reads it under its own name.
   2. If it is a calculation from Silver values that any model can use, add a rule to `silver/derive.py`.
   3. If it is only a choice for the model (a default, a setting), keep it in the translator.
3. Convert each value from its base unit to the model's unit with `Lookup.number(..., unit=...)` or `units.convert`.
4. Make regions or periods in the translator, not in Silver. Use `levels.regions` and `levels.aggregate`.
5. Turn places, links and ports into the model's graph in the translator.
6. Check each output row against a schema in `gold/schemas/<model>.py`, and compare the output with a known case of the model.

`gold/rumi.py` is the smallest example. It writes `ECT_LegacyCapacity.csv` from `LegacyCapacity`, and converts MW to GW.

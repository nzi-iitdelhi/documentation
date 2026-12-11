# Silver at a glance

Silver is the one clean copy of the model inputs. It holds one value for each parameter, technology, place and time, in one set of names and in base units. It is not made for one model. Each model reads Silver through its own translator (Gold), which changes the names and units to those of the model. Each value also keeps a record of where it came from, so a reviewer can trace any number in a model case back to its source file. To add a new model, you write a new translator. Silver itself does not change.

## Purpose and scope

1. This page gives the idea of Silver in a few minutes. It is for a person who builds a translator for a new model.
2. For each column, rule and table, and for the contract a translator must meet, read the [Silver specification](silver-spec.md). For the list of parameters, read [Silver parameters](silver-parameters.md).
3. Terms such as PIER, vintage and day slice are defined at the top of the specification.

## 1. Where Silver sits

```text
  Bronze   every value as each source gives it (PIER, NZI projections, hand fixes, MACRO defaults)
    │  pick one value per key, convert to base units, calculate derived values
    ▼
  Silver   one value per key, one vocabulary, base units, with its history
    │  one translator per model
    ▼
  Gold     the input files of one model (a MACRO case, Rumi files, ...)
```

1. Silver reads only Bronze.
2. Gold reads only Silver. A translator does not read Bronze. The one exception is the demand files, which go directly into the case.

## 2. What Silver holds

| Table | What it holds |
|---|---|
| `silver_NZI` | The values: one row per value, with its unit and its history |
| `silver_places` | The places and how they nest: 1 country, 5 regions, 25 states |
| `silver_links` | The links that move a carrier from one place to another |
| `silver_ports` | The carrier that goes into, comes out of, or is stored in each technology |
| `silver_build` | One row per build: when, from which Bronze build, the code commit, who ran it |

## 3. One value, one key

1. A value is found by its key: parameter, technology, place, other end of a link, build year (vintage), year, season and hour of the day.
2. A key part that is empty means "every one". For example, a value with no year holds for every year.
3. When two sources give the same value, a fixed priority picks one. A hand fix wins over a projection, and a projection wins over PIER.
4. A value given for a region or the country can also hold for each state in it. When the state and the region both have a value, the source priority decides first, then the nearest place. Capacities and other totals are the exception: they stay at the place they were given for, because a copy to each state would count them many times.

## 4. One vocabulary, base units

1. The parameter names are the PIER names, plus names for derived values (for example `NetHeatRate` or `OvernightCapex`).
2. Each value from a source is in the base unit of its dimension: MW, MWh, t, m3, Million Rupees, km, year. A derived value is in the unit of its rule (for example `StorageDuration` in hours). Each row gives its unit. A model translator converts to the unit that its model needs.
3. A new model's parameter that means the same as a Silver parameter is not a new Silver parameter. The translator maps the name.
4. A new model's parameter that has no Silver equivalent becomes a new parameter in the same `silver_NZI` table. This holds also for the model's own defaults and settings ([specification, section 9.3](silver-spec.md#93-a-model-field-with-no-silver-equivalent)).

## 5. Each value keeps its history

Next to the value and its unit, each row tells:

1. **Where it came from**: the source kind (PIER, projection, hand fix and so on) and the Bronze source file.
2. **How it got there**: given by a source (`native`), copied from a region or the country (`copied down`), or calculated (`derived`).
3. **For a calculated value**: the workbook step that the formula replaces and the parameters that it read.
4. **Gaps**: a value that Silver cannot give yet is stored as empty. It is not stored as zero.

## 6. Builds keep history

1. Each build of Silver is kept. Nothing is overwritten.
2. A build stores only the values that changed since its parent build. This keeps the database small, and the "View changes" page shows the changes between two builds.
3. Builds can branch from any earlier build, like commits in git.

## 7. What a new model builder does

1. Make a Silver build and load it ([specification, section 8.1](silver-spec.md#81-get-a-silver-build)).
2. Read values with `Lookup`, in the unit that your model needs ([section 8.3](silver-spec.md#83-lookup)).
3. Map Silver names to your model's names in your own translator. Do not add the model's names for Silver parameters to Silver.
4. Meet the translator contract: the `translate` signature, the report rows, and the entry in `pipeline.py: TRANSLATORS` ([section 9.1](silver-spec.md#91-translator-contract)).
5. Write your model's files, and compare them with a known case of your model.

For an example, read `gold/rumi.py`, the reference translator ([section 9.2](silver-spec.md#92-the-reference-translator)). It writes one Rumi file from Silver.

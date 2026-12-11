# Silver parameters

The parameters of a Silver build: for each one, the technologies it has values for, its units, its value type, the key parts it is given by, and the source kinds of its values. A translator author uses this page to map each model field to a Silver parameter. The rules behind these columns are in the [Silver specification](silver-spec.md).

## Purpose and scope

1. This page is generated from one Silver build. A later build can add a parameter or a technology.
2. To make the tables for the build you have, run:

    ```bash
    uv run python -m supply_side.prescenario.silver.catalog runs/coal-example/prescenario.sqlite
    ```

3. **Unit** "none" is a name, a flag or a plain number (Silver specification, section 5). A parameter with more than one unit has values from sources with different units, for example `MaxTransit`: MW for `ELECTRICITY`, t or m3 per year for the other fuels, and no unit for `THERMAL_COAL`. Read each value with its own unit.
4. **Keyed by** lists the key parts that some value of the parameter has (section 3.2). A key part that is not listed is `NULL`: the value holds for every one.
5. **Source kinds** are those of section 4.2, and `derived` for a formula (section 6).
6. Generated with `make prescenario` (the repository's `inputs/`), Silver build 1, code commit `08a049f`.

## Parameters for every model

| Parameter | Technologies | Unit | Type | Keyed by | Source kinds |
|---|---|---|---|---|---|
| `AnnualOutputPerUnitCapacity` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | none | float | none | PIER |
| `AvailabilityCap` | `EG_COAL` | `fraction` | float | none | assumption |
| `AvailabilityFlat` | `EG_CCGT`, `EG_OCGT`, `EG_PHWR`, `EG_SMR` | `fraction` | float | none | assumption |
| `AvailabilityLessSelfCons` | `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | none | bool | none | assumption |
| `AvailableUF` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | `fraction` | float | vintage, season, day slice | derived |
| `AVTaxOHDom` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | none | float | year | PIER |
| `AVTaxOHImp` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `ELECTRICITY`, `NATGAS`, `THERMAL_COAL` | none | float | year | PIER |
| `BalancingArea` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | none | text | none | PIER |
| `BalancingTime` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | none | text | none | PIER |
| `BalCycles` | `PUMPED_STOR` | none | float | none | PIER |
| `BalLifetime` | `PUMPED_STOR` | none | float | none | PIER |
| `CapacityDerating` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none | float | vintage | PIER |
| `CapacityUnit` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | none | text | none | PIER |
| `ChargeEfficiency` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `fraction` | float | vintage, year | derived, projection |
| `Comment` | `PUMPED_STOR`, `TWOHR_BATTERY` | none | text | none | PIER |
| `ConvEff` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | `fraction` | float | vintage, year | PIER |
| `CumulativeMaxCapacity` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `MW` | float | year | derived |
| `CumulativeMinCapacity` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `MW` | float | year | derived |
| `DepthOfDischarge` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none | float | vintage | PIER |
| `DischargeEfficiency` | `EG_LH`, `EG_SH`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `fraction` | float | vintage, year | derived, projection |
| `Distance` | `ELECTRICITY` | `km` | float | year, to | projection |
| `DomEmissionFactor` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `EG_COAL`, `EG_PHWR`, `EG_SMR`, `NATGAS`, `THERMAL_COAL` | `t / t` | float | vintage, year | PIER, assumption |
| `DomEnergyDensity` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | `MWh / m3`, `MWh / t` | float | none | PIER |
| `DomesticPrice` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | none | float | year | PIER |
| `DomOrImp` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none | text | none | PIER |
| `Efficiency` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none | float | vintage, year | PIER |
| `EmissionCarrier` | `EG_BIOMASS` | none | text | none | assumption |
| `EmissionRate` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_OCGT`, `EG_PHWR`, `EG_SMR` | `t / MWh` | float | vintage, year | derived |
| `EmissionType` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `EG_COAL`, `NATGAS`, `THERMAL_COAL` | none | text | vintage, year | PIER |
| `EnergyUnit` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | none | text | none | PIER |
| `expandable` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_PHWR` | none | bool | vintage | assumption |
| `FixedCost` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none, `Million Rupees / MW / year` | float | vintage, year | PIER |
| `FixedOM` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_OCGT`, `EG_PHWR`, `EG_SMR` | `Million Rupees / MW / year` | float, int | none | assumption |
| `FixedOMCost` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | `Million Rupees / MW / year` | float | vintage, year | derived, projection |
| `FixedTaxOHDom` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `ELECTRICITY`, `NATGAS`, `THERMAL_COAL` | none | float | year | PIER |
| `FixedTaxOHImp` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `ELECTRICITY`, `NATGAS`, `THERMAL_COAL` | none | float | year | PIER |
| `FuelPrice1` | `ATOMIC`, `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | `Million Rupees / MWh` | float | year | base case copy, derived, projection |
| `FuelPrice2` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | `Million Rupees / MWh` | float | year | derived, projection |
| `FuelSupplyMax1` | `ATOMIC`, `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | `MWh` | float, int | year | base case copy, derived, projection |
| `FuelSupplyMax2` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | `MWh` | float | year | derived, projection |
| `ImpEmissionFactor` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `EG_COAL`, `NATGAS`, `THERMAL_COAL` | none | float | vintage, year | PIER |
| `ImpEnergyDensity` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | `MWh / m3`, `MWh / t` | float | none | PIER |
| `ImportPrice` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `ELECTRICITY`, `NATGAS`, `THERMAL_COAL` | none | float | year | PIER |
| `Inflator_2020Rs_to_2024Rs` | `ALL` | `2024Rs per 2020Rs` | float | none | assumption |
| `InServiceCapacity` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_PHWR`, `EG_SH`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDON` | `MW` | float | vintage, year | derived |
| `LegacyCapacity` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_PHWR`, `EG_SH`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDON`, `PUMPED_STOR` | `MW` | float | none | PIER |
| `LegacyVintage` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_PHWR`, `EG_SH`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `ELECTRICITY`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none | int | none | assumption |
| `Lifetime` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `ELECTRICITY`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `year` | float | vintage, year, to | PIER, projection |
| `LifetimeCycles` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none | float | year | PIER |
| `LifetimeYears` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none | float | year | PIER |
| `MassDensity` | `NATGAS` | `t / m3` | float | none | assumption |
| `MaxAnnualUF` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | `fraction` | float | vintage, year | PIER |
| `MaxCapacity` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `MW` | float | year | PIER |
| `MaxChargeRate` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none | float | none | PIER |
| `MaxDischargeRate` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none | float | none | PIER |
| `MaxDomesticProd` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | none | float | year | PIER |
| `MaxImport` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `ELECTRICITY`, `NATGAS`, `THERMAL_COAL` | none | float | year, season | PIER |
| `MaxRampDownRate` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | `fraction` | float | vintage | PIER |
| `MaxRampUpRate` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | `fraction` | float | vintage | PIER |
| `MaxTransit` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `ELECTRICITY`, `NATGAS`, `THERMAL_COAL` | none, `MW`, `m3 / year`, `t / year` | float | year, to | PIER |
| `MaxUF` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | `fraction` | float | vintage, season, day slice | PIER |
| `min_stable_output` | `EG_COAL` | `fraction` | float | none | base case copy |
| `MinCapacity` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `MW` | float | year | PIER |
| `MinStorageLevel` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `fraction` | float | vintage | derived |
| `NaturalGasKgPerM3` | `NATGAS` | none | float | none | assumption |
| `NetHeatRate` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_OCGT`, `EG_PHWR`, `EG_SMR` | `MWh / MWh` | float | vintage, year | derived |
| `NonEnergyShare` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | none | float | year | PIER |
| `OvernightCapex` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `ELECTRICITY`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `Million Rupees / MW` | float | vintage, year, to | derived, projection |
| `PhysicalUnit` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | none | text | none | PIER |
| `Potential` | `EG_LH`, `EG_SH`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `ELECTRICITY`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `MW` | float, int | none | assumption, base case copy |
| `Remarks` | `BIOGAS` | none | text | year | PIER |
| `RetCapacity` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDON` | `MW` | float | year | PIER |
| `SelfCons` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | `fraction` | float | vintage | PIER |
| `StorageDuration` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `hour` | float | none | derived |
| `StorPeriodicity` | `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | none | text | none | PIER |
| `TransitLoss` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `ELECTRICITY`, `NATGAS`, `THERMAL_COAL` | `fraction` | float | year, to | PIER |
| `TxInflator` | `ELECTRICITY` | none | float | none | assumption |
| `TxLineCostPerKm` | `ELECTRICITY` | none | int | none | assumption |
| `TxRatedCapacity` | `ELECTRICITY` | none | int | none | assumption |
| `TxRupeesPerAud` | `ELECTRICITY` | none | float | none | assumption |
| `TxSubstationCost` | `ELECTRICITY` | none | int | none | assumption |
| `TxSubstationExtraCost` | `ELECTRICITY` | none | int | none | assumption |
| `UnmetDemandPrice` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `NATGAS`, `THERMAL_COAL` | `Million Rupees / MWh` | float | year | derived |
| `UnmetDemandValue` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `ELECTRICITY`, `NATGAS`, `THERMAL_COAL` | `Million Rupees / MWh`, `Million Rupees / m3`, `Million Rupees / t` | float | year | PIER |
| `VarCost` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON` | none | float | vintage, year | PIER |
| `VariableOMCost` | `BIOGAS`, `BIOMASS`, `BIOMASS_WASTE`, `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `ELECTRICITY`, `NATGAS`, `THERMAL_COAL` | `Million Rupees / MWh`, `Million Rupees / m3`, `Million Rupees / t` | float | vintage, year, to | PIER, projection |
| `VintageLifetime` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_OCGT`, `EG_PHWR`, `EG_SMR` | `year` | float | vintage, year | derived |
| `wacc` | `EG_BIOMASS`, `EG_CCGT`, `EG_COAL`, `EG_LH`, `EG_OCGT`, `EG_PHWR`, `EG_SH`, `EG_SMR`, `EG_SOLARGM`, `EG_SOLARRF`, `EG_WINDOFF`, `EG_WINDON`, `ELECTRICITY`, `FOURHR_BATTERY`, `PUMPED_STOR`, `SIXHR_BATTERY`, `TWOHR_BATTERY` | `fraction` | float | vintage | assumption, projection |

## MACRO settings and defaults

Rows with technology `MACRO` (MACRO case settings) or `ThermalPower` (MACRO defaults). Only the MACRO translator reads them (Silver specification, rule 4).

| Parameter | Technologies | Unit | Type | Keyed by | Source kinds |
|---|---|---|---|---|---|
| `can_expand` | `ThermalPower` | none | bool | none | macro default |
| `can_retire` | `ThermalPower` | none | bool | none | macro default |
| `capacity_size` | `ThermalPower` | none | float | none | macro default |
| `case_settings--DiscountRate` | `MACRO` | none | float | none | macro case |
| `case_settings--ExpansionHorizon` | `MACRO` | none | text | none | macro case |
| `case_settings--ParameterScaling` | `MACRO` | none | bool | none | macro case |
| `case_settings--SolutionAlgorithm` | `MACRO` | none | text | none | macro case |
| `case_settings--WriteFullTimeseries` | `MACRO` | none | bool | none | macro case |
| `commodity--Biogas` | `MACRO` | none | text | none | macro case |
| `commodity--Biomass` | `MACRO` | none | text | none | macro case |
| `commodity--Biomass_Waste` | `MACRO` | none | text | none | macro case |
| `commodity--CO2` | `MACRO` | none | text | none | macro case |
| `commodity--CO2Captured` | `MACRO` | none | text | none | macro case |
| `commodity--Coal` | `MACRO` | none | text | none | macro case |
| `commodity--Electricity` | `MACRO` | none | text | none | macro case |
| `commodity--NaturalGas` | `MACRO` | none | text | none | macro case |
| `commodity--Uranium` | `MACRO` | none | text | none | macro case |
| `DemandYear` | `MACRO` | none | int | year | macro case |
| `electricity_consumption` | `ThermalPower` | none | float | none | macro default |
| `emission_rate` | `ThermalPower` | none | float | none | macro default |
| `existing_capacity` | `ThermalPower` | none | float | none | macro default |
| `fixed_om_cost` | `ThermalPower` | none | float | none | macro default |
| `fuel_commodity` | `ThermalPower` | none | text | none | macro default |
| `fuel_consumption` | `ThermalPower` | none | float | none | macro default |
| `investment_cost` | `ThermalPower` | none | float | none | macro default |
| `macro_settings--AutoCreateLocations` | `MACRO` | none | bool | none | macro case |
| `macro_settings--AutoCreateNodes` | `MACRO` | none | bool | none | macro case |
| `macro_settings--ConstraintScaling` | `MACRO` | none | bool | none | macro case |
| `macro_settings--EnableJuMPStringNames` | `MACRO` | none | bool | none | macro case |
| `macro_settings--OutputLayout` | `MACRO` | none | text | none | macro case |
| `macro_settings--OverwriteResults` | `MACRO` | none | bool | none | macro case |
| `macro_settings--WriteSubcommodities` | `MACRO` | none | bool | none | macro case |
| `min_down_time` | `ThermalPower` | none | int | none | macro default |
| `min_up_time` | `ThermalPower` | none | int | none | macro default |
| `nodes--Biogas--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biogas_load--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biogas_load--constraints--MaxNonServedDemandConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biogas_load--constraints--MaxNonServedDemandPerSegmentConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biogas_load--max_nsd` | `MACRO` | `fraction` | int | none | macro case |
| `nodes--Biomass--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biomass_load--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biomass_load--constraints--MaxNonServedDemandConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biomass_load--constraints--MaxNonServedDemandPerSegmentConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biomass_load--max_nsd` | `MACRO` | `fraction` | int | none | macro case |
| `nodes--Biomass_Waste--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biomass_Waste_load--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biomass_Waste_load--constraints--MaxNonServedDemandConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biomass_Waste_load--constraints--MaxNonServedDemandPerSegmentConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Biomass_Waste_load--max_nsd` | `MACRO` | `fraction` | int | none | macro case |
| `nodes--co2_sink--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--co2_sink--constraints--CO2CapConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--co2_sink--price_unmet_policy--CO2CapConstraint` | `MACRO` | none | int | none | macro case |
| `nodes--co2_sink--rhs_policy--CO2CapConstraint` | `MACRO` | `t / year` | int | none | macro case |
| `nodes--Coal--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Coal_load--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Coal_load--constraints--MaxNonServedDemandConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Coal_load--constraints--MaxNonServedDemandPerSegmentConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Coal_load--max_nsd` | `MACRO` | `fraction` | int | none | macro case |
| `nodes--Electricity--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Electricity--constraints--MaxNonServedDemandConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Electricity--constraints--MaxNonServedDemandPerSegmentConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--Electricity--max_nsd` | `MACRO` | `fraction` | int | none | macro case |
| `nodes--Electricity--price_nsd` | `MACRO` | `Million Rupees / MWh` | int | none | base case copy |
| `nodes--hydro_source--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--NaturalGas--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--NaturalGas_load--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--NaturalGas_load--constraints--MaxNonServedDemandConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--NaturalGas_load--constraints--MaxNonServedDemandPerSegmentConstraint` | `MACRO` | none | bool | none | macro case |
| `nodes--NaturalGas_load--max_nsd` | `MACRO` | `fraction` | int | none | macro case |
| `nodes--Uranium--constraints--BalanceConstraint` | `MACRO` | none | bool | none | macro case |
| `PeriodLength` | `MACRO` | `year` | int | year | macro case |
| `PeriodOn` | `MACRO` | none | bool | year | macro case |
| `ramp_down_fraction` | `ThermalPower` | none | float | none | macro default |
| `ramp_up_fraction` | `ThermalPower` | none | float | none | macro default |
| `SilverYear` | `MACRO` | none | int | year | macro case |
| `startup_cost` | `ThermalPower` | none | float | none | macro default |
| `startup_fuel_consumption` | `ThermalPower` | none | float | none | macro default |
| `Subperiod` | `MACRO` | none | int | season | macro case |
| `SubperiodFirstDay` | `MACRO` | none | int | season | macro case |
| `SubperiodRepDay` | `MACRO` | none | int | season | macro case |
| `time_data--HoursPerSubperiod--Biogas` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerSubperiod--Biomass` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerSubperiod--CO2` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerSubperiod--CO2Captured` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerSubperiod--Coal` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerSubperiod--Electricity` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerSubperiod--NaturalGas` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerSubperiod--Uranium` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerTimeStep--Biogas` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerTimeStep--Biomass` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerTimeStep--CO2` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerTimeStep--CO2Captured` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerTimeStep--Coal` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerTimeStep--Electricity` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerTimeStep--NaturalGas` | `MACRO` | none | int | none | macro case |
| `time_data--HoursPerTimeStep--Uranium` | `MACRO` | none | int | none | macro case |
| `time_data--NumberOfSubperiods` | `MACRO` | none | int | none | macro case |
| `time_data--TotalHoursModeled` | `MACRO` | none | int | none | macro case |
| `timedata` | `ThermalPower` | none | text | none | macro default |
| `uc` | `ThermalPower` | none | bool | none | macro default |
| `variable_om_cost` | `ThermalPower` | none | float | none | macro default |

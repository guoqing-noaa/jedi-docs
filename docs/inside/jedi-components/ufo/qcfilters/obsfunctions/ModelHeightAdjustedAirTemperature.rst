.. _ModelHeightAdjustedAirTemperature:

ModelHeightAdjustedAirTemperature
=================================

The :code:`ModelHeightAdjustedAirTemperature` ObsFunction adjusts a surface observation value
from station height to model surface height using a temperature lapse rate correction.

The adjustment formula is:

.. math::

   T_{\text{adjusted}} = T_{\text{obs}} + \Gamma \times (Z_{\text{station}} - Z_{\text{model}})

where :math:`\Gamma` is the lapse rate (K/m), :math:`Z_{\text{station}}` is the observation station
height, and :math:`Z_{\text{model}}` is the model surface height.

Two lapse rate modes are supported:

- **constant** (default): Uses a fixed lapse rate, configurable in K/km (default 6.5 K/km).
- **local**: Computes the lapse rate from the model temperature profile between two specified
  model levels near the surface, with optional bounds clamping.

Options
-------

* :code:`elevation` *(required)*: The station elevation variable
  (e.g. :code:`MetaData/stationElevation`).
* :code:`obs variable name` *(optional, default: "airTemperatureAt2M")*: Name of the observation
  variable to adjust. The function reads :code:`ObsValue/<obs variable name>`.
* :code:`temperature lapse rate` *(optional)*: A nested block configuring the lapse rate.
  If omitted, the default constant lapse rate of 6.5 K/km is used.

  * :code:`option` *(optional, default: "constant")*: Either :code:`"constant"` or :code:`"local"`.
  * :code:`value` *(optional, default: 6.5)*: Constant lapse rate value in K/km. Used when
    :code:`option` is :code:`"constant"`.
  * :code:`level1` *(optional, default: 1)*: Lower model level index (1-based, counted from the
    surface). Used when :code:`option` is :code:`"local"`.
  * :code:`level2` *(optional, default: 2)*: Upper model level index (1-based, counted from the
    surface). Used when :code:`option` is :code:`"local"`.
  * :code:`bounds` *(optional)*: If specified, clamp the computed local lapse rate to the given
    range. Contains:

    * :code:`minvalue` *(required)*: Minimum allowed lapse rate in K/km.
    * :code:`maxvalue` *(required)*: Maximum allowed lapse rate in K/km.

Required GeoVaLs
----------------

* :code:`GeoVaLs/height_above_mean_sea_level_at_surface` — always required.
* :code:`GeoVaLs/air_temperature` — required when :code:`option` is :code:`"local"`.
* :code:`GeoVaLs/height_above_mean_sea_level` — required when :code:`option` is :code:`"local"`.

These are requested automatically via :code:`requiredVariables()` and do not need additional YAML
configuration.

Examples
--------

**Default behaviour** (constant 6.5 K/km, backward-compatible):

.. code-block:: yaml

   - filter: Variable Assignment
     assignments:
     - name: DerivedObsValue/airTemperatureAt2M
       type: float
       function:
         name: ObsFunction/ModelHeightAdjustedAirTemperature
         options:
           elevation:
             name: MetaData/stationElevation

**Constant lapse rate with custom value** (e.g. 5.0 K/km):

.. code-block:: yaml

   - filter: Variable Assignment
     assignments:
     - name: DerivedObsValue/airTemperatureAt2M
       type: float
       function:
         name: ObsFunction/ModelHeightAdjustedAirTemperature
         options:
           elevation:
             name: MetaData/stationElevation
           temperature lapse rate:
             option: constant
             value: 5.0

**Local lapse rate** computed between model levels 1 and 10 (counted from surface), with bounds:

.. code-block:: yaml

   - filter: Variable Assignment
     assignments:
     - name: DerivedObsValue/airTemperatureAt2M
       type: float
       function:
         name: ObsFunction/ModelHeightAdjustedAirTemperature
         options:
           elevation:
             name: MetaData/stationElevation
           obs variable name: airTemperatureAt2M
           temperature lapse rate:
             option: local
             level1: 1
             level2: 10
             bounds:
               minvalue: 0.5
               maxvalue: 10.0

Notes
-----

- Level indices are 1-based and counted from the surface upward (level 1 is the first model level
  above the surface).
- When using :code:`"local"` mode, if the height difference between the two levels is less than 1 m,
  the standard lapse rate (6.5 K/km) is used as a fallback to avoid numerical instability.
- When :code:`bounds` are specified, the computed local lapse rate is clamped to
  :code:`[minvalue, maxvalue]` before applying the adjustment.

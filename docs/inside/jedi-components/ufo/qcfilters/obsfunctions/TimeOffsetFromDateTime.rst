.. _TimeOffsetFromDateTime:

TimeOffsetFromDateTime
======================

The :code:`TimeOffsetFromDateTime` ObsFunction computes the time offset (in seconds) from
:code:`MetaData/dateTime` relative to a user-specified reference time.

.. math::

   \text{timeOffset} = \text{dateTime} - \text{referenceTime} \quad \text{(seconds)}

This is useful for satellite radiance observations that provide :code:`MetaData/dateTime` in
epoch format and need a :code:`MetaData/timeOffset` variable (in seconds relative to the
analysis time) for the TimeWindowCheck filter.

Options
-------

* :code:`reference time` *(required)*: Reference time in ISO 8601 format
  (e.g., :code:`"2024-05-06T23:00:00Z"`). The output is :code:`dateTime - referenceTime`
  in seconds.
* :code:`datetime variable` *(optional, default: "MetaData/dateTime")*: Input variable
  containing the datetime values.

Example
-------

**Basic usage** — compute timeOffset relative to an analysis time:

.. code-block:: yaml

    - filter: Variable Assignment
      assignments:
      - name: DerivedMetaData/timeOffset
        type: float
        function:
          name: ObsFunction/TimeOffsetFromDateTime
          options:
            reference time: "2024-05-06T23:00:00Z"

**Custom input variable:**

.. code-block:: yaml

    - filter: Variable Assignment
      assignments:
      - name: DerivedMetaData/timeOffset
        type: float
        function:
          name: ObsFunction/TimeOffsetFromDateTime
          options:
            reference time: "2024-05-06T23:00:00Z"
            datetime variable: MetaData/dateTime

Notes
-----

- The output is a float representing seconds. Negative values indicate the observation
  occurred before the reference time; positive values indicate after.
- Missing datetime values produce missing float output.
- The input :code:`dateTime` variable is stored as epoch seconds in ioda but is automatically
  converted to :code:`util::DateTime` objects when read — the subtraction operates on proper
  datetime objects, not raw integers.

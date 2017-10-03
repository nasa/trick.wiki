
The measurement units field for each parameter requires the following syntax:

`( <units_spec> )`

Each units specification may be a units primitive,
or a combination of units primitives.
A units primitive in the Metric system may also be combined with a prefix to
specify decimal multiples and submultiples, such as mm for millimeters, km for
kilometers, etc.

The rules for combining units primitives are as follows:

`<units_product>[/<units_product>[/<units_product>...]]` where `<units_product>` is defined as:

`<units_primitive>[2|3][ *<units_primitive>[2|3] [ *<units_primitive>[2|3] ...] ]`

Where the units primitives are:

- UNITS_TIME "Units of Time"
- UNITS_LENGTH "Units of Length"
- UNITS_ANGLE "Units of Angle"
- UNITS_MASS "Units of Mass"
- UNITS_FORCE "Units of Force"
- UNITS_ELECTRIC_POTENTIAL "Units of Electric Potential"
- UNITS_ELECTRIC_CURRENT "Units of Electric Current"
- CTRIC_RESISTANCE "Units of Electric Resistance"
- UNITS_TEMPERATURE "Units of Temperature"
- UNITS_GAIN "Units of Gain"
- UNITS_ENERGY "Units of Energy"
- UNITS_POWER "Units of Power"
- UNITS_PRESSURE "Units of Pressure"
- UNITS_UNITLESS "Unitless"

Use of "--" is not allowed for any parameter that should have a measurement units specification.

Maximum exponent of 3 is allowed for measurement units.

For example, the following all represent the same units specification:

- m/s2
- m/s*s
- m/s/s

Also, see the following units conversion interfaces:
- Unit Class
- Units C Interface


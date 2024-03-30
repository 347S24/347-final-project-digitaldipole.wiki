## [SciPy](https://scipy.org)
[List of Constants and Units](https://docs.scipy.org/doc/scipy/reference/constants.html)


### install
  - `python -m pip install scipy`

### import
  - `from scipy import constants`

### Usage
* Get a constant's value: `constants.value('elementary charge')`
* Get a constant's precision: `constants.precision('proton mass')`
* Get a constant's unit: `constants.unit('proton mass')`
* Search for a unit with similar name: find('boltzmann')
  * returns a list of matching units if `kwarg` `disp` is not set to `True` (`False` by default)

#### Helpers
* Convert between units of temperature: `constants.convert_temperature(val, old_scale, new_scale)`

`val` : `array_like`
  - Value(s) of the temperature(s) to be converted expressed in the original scale.

Supported scales are Celsius (‘Celsius’, ‘celsius’, ‘C’ or ‘c’), Kelvin (‘Kelvin’, ‘kelvin’, ‘K’, ‘k’), Fahrenheit (‘Fahrenheit’, ‘fahrenheit’, ‘F’ or ‘f’), and Rankine (‘Rankine’, ‘rankine’, ‘R’, ‘r’).



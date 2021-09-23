This is non-exhaustive documentation of the coding style we use while developing Sirepo.

The style is ever evolving as we learn more about the problem we are solving and the languages we are using. If you see something that does not conform to a style described here it is likely that our style has evolved and it is time to refactor that code!

# Python
Our Python style inherits from the [pykern coding style](https://github.com/radiasoft/pykern/wiki/CodingStyle).

## Imports
Do not use aliases for imports (ex. `import numpy as np`). Aliases lead to confusion about where an import comes from and what the alias should be.

We no longer support py2 so if you see `from __future__` you can remove them.

# JavaScript

## Strings
We support ES6 so use template strings when you see fit. In the case of multiline strings they are preferred over our older syntax of `['foo', 'bar'].join('').
First you need to initialize appearances library:
Appearances appearances = Appearances("appearances.dat")
```cpp
#include "appearances.h"

Appearances library = Appearances("appearances.dat");
try {
    library.parseAppearancesFromFile("1285");
} catch (std::exception& e) {
    std::cout << e.what() << std::endl;
}
```

#### Appearances.parseAppearancesFromFile(string path)
```
- Loads all appearances from .dat file
params:
* path, a string, path to appearances file with extension .dat
returns: void
```
#### Appearances.parseAppearancesFromMemory(std::stringstream& input)
```
- Loads all appearances from memory buffer (std::stringstream)
params:
* input, stringstream object to parse from
returns: void
```
#### Appearances.getAppearances(ObjectType type)
```
-- returns vector with all appearances of given type
params:
* type, ObjectType, type of appearance to get from the library
returns: std::vector<TibiaAppearance>
```

### ObjectType
```cpp
OBJECT_TYPE_ITEM = 0,
OBJECT_TYPE_LOOKTYPE = 1,
OBJECT_TYPE_EFFECT = 2,
OBJECT_TYPE_MISSILE = 3,
```


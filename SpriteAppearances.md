## List of methods and features.

### SpriteAppearances class

First you need to initialize sprite appearances library:
```cpp
SpriteAppearances library = SpriteAppearances();
try {
    library.loadSpriteSheets("1285", false);
} catch (std::exception& e) {
    std::cout << e.what() << std::endl;
}
```

#### SpriteAppearances.loadSpriteSheets(string dir, bool loadData)
```
- Loads all sprite sheets contained in catalog-content
params:
* dir, a string, path to directory with catalog-content.json and all assets
* loadData, boolean, default true, when false loads only sprite sheet data, such as firstId, layout and so on
returns: void
```
#### SpriteAppearances.loadSpriteSheet(SpriteSheetPtr sheet)
```
- loads single sprite sheet if it isn't loaded already
params:
* sheet, a pointer to your sprite sheet, usually extracted via `SpriteAppearances.getSheetBySpriteId`
returns: void
```
#### SpriteAppearances.getSheetBySpriteId(int spriteId)
```
-- returns sprite sheet pointer by sprite id
params:
* spriteId, an int, sprite id number
returns: SpriteSheetPtr
```
#### SpriteAppearances.exportSpriteImage(int id, string path)
```
-- exports sprite to bmp image
params:
* spriteId, an int, sprite id number
* path where to save sprite image ex. /sprites/sprite-id.bmp
returns: void
```
#### SpriteAppearances.getSprite(int id)
```
-- gets a single sprite and returns it
params:
* spriteId, an int, sprite id number
* path where to save sprite image ex. /sprites/sprite-id.bmp
returns: SpritePtr
```
#### SpriteAppearances.getSpritesCount()
```
-- returns all sprites count
returns: int
```

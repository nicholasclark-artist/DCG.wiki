[img_exportPool]: https://github.com/nicholasclark-artist/DCG/wiki/media/tool_export_pool.jpg "img_exportPool"

Dynamic Combat Generator comes with a few editor tools to complement the [Settings Framework](https://github.com/nicholasclark-artist/DCG/wiki/Settings-Framework).

### Export Default Settings
This simple tool exports all of DCG's default config-based settings to the clipboard.

### Export Pool from Selection
This tool is useful for creating custom unit pools. It grabs your selected objects from the EDEN editor and compiles them into a DCG config entry.

1. Uncheck *Place vehicles with crew* in the Assets tab     
2. Place objects of same type and side    
    - TYPES: Man, Land Vehicle, Air
    - SIDES: East, West, Independent, Civilian    
3. Select objects    
4. Export objects to clipboard using `(TOOLS >> DYNAMIC COMBAT GENERATOR >> EXPORT POOL FROM SELECTION)`     
5. Paste entry into appropriate class in server config or mission config, see [Settings Framework](https://github.com/nicholasclark-artist/DCG/wiki/Settings-Framework)

![][img_exportPool]

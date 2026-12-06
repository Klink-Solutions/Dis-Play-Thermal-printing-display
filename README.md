# Dis-Play-Thermal-printing-display
### Recipte printer notes to star your day!
A small hardware and firmware project to print daily weather report to your life!
<img width="506" height="783" alt="Screenshot 2026-11-02 at 00 01 58" src="https://github.com/user-attachments/assets/6077fa7e-ae3f-4bd9-b95c-d2540cdd14e0" />
<img width="1285" height="887" alt="Screenshot 2026-12-06 at 11 34 46" src="https://github.com/user-attachments/assets/b2cf4666-d225-44e3-b56a-57aa4e328b8a" />


## What is this?

How can we get away from our screens and return to basics. Especially in early mornings we should not have to stare at our phones first thing to see how the day will turn out. This printer will instead print out the weather for you (and maybe wake you up with its little whirr) 

The future goals:

- Design a nice case
- Expand to print transit times and maybe evensend messages



## Repository content
| Path | Contents |
|------|----------|
|[cad](cad.md)|	Future CAD|
|[designer/](designer/)| The recipte designer HTML|
|[firmware/](firmwear/)| Arduino file for on device weather fetch|
|[refrences/](refrences/)| Refrences|
|[schematics/](schematics/)| Schematics|
|[BOM.md](BOM.md)|	Bill of materials Halflife|
[Thermal printer BOM.csv](ThermalprinterBOM.csv )|	Full bill of materials|
|[JOURNAL.md](JOURNAL.md)|	Devlog, synced from Half Life|
|[LICENSE](LICENSE)|	MIT licence|
|[README.md](README.md)| You are here|


## BOM 
|Reference Designators|Quantity|Description                                               |Cost/On Hand|Value |Link |
|---------------------|--------|----------------------------------------------------------|------------|------|-----|
|C1, C3               |2       |Capacitor - Generic                                       |On Hand |100uF ||
|C2                   |1       |Capacitor - Generic                                       |On Hand |1000uF||
|D1                   |1       |RGB LED|On Hand|      ||
|J2                   |1       |USB Type C Breakout board|$7.35|      |https://www.amazon.de/-/en/Youmile-Pieces-Breakout-Welding-Connector/dp/B0DBQ6XBDG?th=1|
|JP1                  |1       |Pin Header 1X6|On Hand      |      ||
|S1                   |1       |Contact switch|On Hand|      ||
|U1                   |1       |Esp32 |On Hand|      ||
|P1                   |1       |GOOJPRT QR701 Thermal Printer Module - TTL |$21.60|      |https://de.aliexpress.com/item/1005004161681842|

## Help

Contact author 

## Author

Lucas Klemmer  
klinksolutions22@gmail.com

## License
MIT LIcense

If anyone ends up reproducing this project  or making it even better I would be happy to see your improvements and add them to the official release.

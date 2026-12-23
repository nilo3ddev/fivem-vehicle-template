# fivem-vehicle-template

A starting point for an add-on vehicle resource on FiveM: the folder layout, an `fxmanifest.lua` with the right `data_file` lines, and the four meta files filled with working values for a car called `mycar`.

```
fivem-vehicle-template/
├── fxmanifest.lua
├── data/
│   ├── vehicles.meta        model, textures, LOD distances, class
│   ├── handling.meta        physics: mass, grip, gears, suspension
│   ├── carvariations.meta   factory colours and which modkit it uses
│   └── carcols.meta         the modkit (tuning parts) and its ID
└── stream/                  mycar.yft, mycar_hi.yft, mycar.ytd go here
```

## Use it

1. Copy the folder into your server's `resources` and rename it.
2. Put your model files in `stream/`: `mycar.yft`, `mycar_hi.yft` and `mycar.ytd`.
3. Replace `mycar` / `MYCAR` in the four meta files with your model name. The `modelName` must match the `.yft` file name, and `handlingId` must match `handlingName`.
4. Add `ensure <folder name>` to `server.cfg`, restart, and spawn the vehicle by its model name. Base game cars have model names too: the [FiveM car codes list](https://nilo3d.com/tools/fivem-car-codes/) has all 921 with the game build each one needs.

## Things that break silently

- **Modkit ID clashes.** The kit in `carcols.meta` uses ID `850`. If another resource on your server uses the same ID, tuning breaks on one of them. Pick a free one. You can check all your `carcols.meta` files at once in the browser with the [carcols ID conflict checker](https://nilo3d.com/tools/carcols-id-checker/).
- **Texture size.** FXServer warns when an asset goes past 16 MiB of physical memory, and oversized vehicles are a common cause of textures disappearing. [YTD texture size checker](https://nilo3d.com/tools/ytd-texture-size/).
- **`vehicles.meta` is cut down.** It only has the common tags. Copy the rest from the stock vehicle you start from.

## The files explained

Each file has a longer write-up, field by field:

- [How to add an add-on vehicle to a FiveM server](https://nilo3d.com/guides/add-on-vehicle-fivem/)
- [vehicles.meta explained](https://nilo3d.com/guides/vehicles-meta-explained/)
- [handling.meta explained](https://nilo3d.com/guides/handling-meta-explained/)
- [carvariations.meta and carcols.meta explained](https://nilo3d.com/guides/carvariations-carcols-meta/)
- [fxmanifest data_file types for vehicles](https://nilo3d.com/guides/fxmanifest-data-file-vehicles/)
- [FiveM add-on vehicle not working? Causes and fixes](https://nilo3d.com/guides/fivem-vehicle-troubleshooting/)
- [Car spawns white, grey or blurry: texture fixes](https://nilo3d.com/guides/fivem-car-no-textures/)
- [Installing a car pack with many vehicles](https://nilo3d.com/guides/install-fivem-car-pack/)
- [FiveM cars: where to get them and what to check before you pay](https://nilo3d.com/guides/fivem-vehicles-buying-guide/)

## License

MIT. Use it for anything.

Maintained by [Nilo3D](https://nilo3d.com), FiveM vehicles, hoverboards and pets.

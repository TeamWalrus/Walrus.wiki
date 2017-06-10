The Card device service `CardDeviceService` deals with interactions between card I/O devices. It deals with `CardData` objects, which is an interface representing card-type specific data.


# Action-initating Methods

These are all static and so can be called from wherever you have a `Context` handy (activity, etc.)

## Scan for devices
`CardDeviceService.scanForDevices(context)`

## Read a card
`CardDeviceService.startCardDataRead(context)`

## Write a card
`CardDeviceService.startCardDataWrite(context, cardData)`


# Getting Results


# `CardData` Objects

* `getType` returns a human-readable description of the card type.
* `textualView` returns a human-readable string of the card data. This is only for display purposes; you can't write cards with this string alone.
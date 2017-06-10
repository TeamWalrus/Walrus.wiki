The Card device service `CardDeviceService` deals with interactions between card I/O devices. It deals with `CardData` objects, which is an interface representing card-type specific data.

# Methods

## Scan for devices
`CardDeviceService.scanForDevices(context)`

## Read a card
`CardDeviceService.startCardDataRead(context)`

## Write a card
`CardDeviceService.startCardDataWrite(context, cardData)`

# `CardData` objects
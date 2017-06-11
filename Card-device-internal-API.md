The `CardDeviceService` handles interactions with card I/O devices. It deals with `CardData` objects.


# `CardData` Objects

`CardData` is an interface representing card-type specific data (HID, ISO14443A, etc.). There are specific subclasses for each type of card (or so).

* `getType` returns a human-readable description of the card type.
* `getHumanReadableText` returns a human-readable string of the card data. This is only for display purposes; you can't write cards with this string alone.


# `CardDeviceService`

## Actions

All the action initiating methods are static and so can be called from wherever you have a `Context`. They all return an *operation ID*, a unique integer that can be used to correlate action invocations to their corresponding results. The operation ID for a given action is returned in its result broadcast intent in its `CardDeviceService.EXTRA_OPERATION_ID` extra.

### Scan for devices
`CardDeviceService.scanForDevices(context)`

If devices are found to be added/removed, a `CardDeviceService.ACTION_DEVICE_CHANGE` broadcast intent is sent (per addition/removal) with the following extras:
- `CardDeviceService.EXTRA_DEVICE_WAS_ADDED`, type `boolean`: whether or not the device was added or removed.
- `CardDeviceService.EXTRA_DEVICE_NAME`, type `String`: friendly device name.

### Read a card
`CardDeviceService.startCardDataRead(context)`

Returns data in a `CardDeviceService.ACTION_READ_CARD_DATA_RESULT` broadcast intent with the following extras:
- `CardDeviceService.EXTRA_CARD_DATA`, type `CardData`: read result (or null on error).

### Write a card
`CardDeviceService.startCardDataWrite(context, cardData)`

Returns data in a `CardDeviceService.ACTION_WRITE_CARD_DATA_RESULT` broadcast intent with the following extras:
- `CardDeviceService.EXTRA_CARD_WRITE_RESULT`, type `boolean`: whether or not the write succeeded.

## Getting Results

Results are returned through broadcast intents, so you'll need to register a receiver like this:

```java
// In your activity:
private BroadcastReceiver broadcastReceiver = new BroadcastReceiver() {
        @Override
        public void onReceive(Context context, Intent intent) {
                switch (intent.getAction()) {
                        case CardDeviceService.ACTION_DEVICE_CHANGE: {
                                // ...
                                break;
                        }

                        case CardDeviceService.ACTION_READ_CARD_DATA_RESULT: {
                                // ...
                                break;
                        }
                }
        }
};

// In your onCreate or whatever:
IntentFilter intentFilter = new IntentFilter();
intentFilter.addAction(CardDeviceService.ACTION_DEVICE_CHANGE);
intentFilter.addAction(CardDeviceService.ACTION_READ_CARD_DATA_RESULT);
LocalBroadcastManager.getInstance(this).registerReceiver(broadcastReceiver, intentFilter);
```

All result intents have the `CardDeviceService.EXTRA_OPERATION_ID` extra, described above.
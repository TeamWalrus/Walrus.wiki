The `CardDeviceService` deals with interactions with card I/O devices. It deals with `CardData` objects, which is an interface representing card-type specific data (HID, Mifare, etc.).


# Actions

All the action initiating methods are static and so can be called from wherever you have a `Context` handy (activity, etc.). They all return an *operation ID*, an integer that can be used to correlate invocations to their corresponding result intents. This operation ID is returned in a result intent through its `CardDeviceService.EXTRA_OPERATION_ID` extra.

## Scan for devices
`CardDeviceService.scanForDevices(context)`

## Read a card
`CardDeviceService.startCardDataRead(context)`

Returns data in a `CardDeviceService.ACTION_READ_CARD_DATA_RESULT` with the following extras:

- `CardDeviceService.EXTRA_CARD_DATA`: `CardData` read (or null on error)

## Write a card
`CardDeviceService.startCardDataWrite(context, cardData)`

Returns data in a `CardDeviceService.ACTION_WRITE_CARD_DATA_RESULT` with the following extras:

- `CardDeviceService.EXTRA_CARD_WRITE_RESULT`: `boolean` whether or not the write succeeded.


# Getting Results

Results are returned as broadcast messages, so you'll need to register a receiver like this:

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

// In your onCreate, etc.:
IntentFilter intentFilter = new IntentFilter();
intentFilter.addAction(CardDeviceService.ACTION_DEVICE_CHANGE);
intentFilter.addAction(CardDeviceService.ACTION_READ_CARD_DATA_RESULT);
LocalBroadcastManager.getInstance(this).registerReceiver(broadcastReceiver, intentFilter);
```

All result intents have the `CardDeviceService.EXTRA_OPERATION_ID` extra, described above.


# `CardData` Objects

* `getType` returns a human-readable description of the card type.
* `getHumanReadableText` returns a human-readable string of the card data. This is only for display purposes; you can't write cards with this string alone.
This sample demonstrates registering a `DetectionCallback` with the DXL fabric to receive _detection_ events when _detections_ occur on managed systems.

The majority of the sample code is shown below:

### Sample Code

```python
class MyDetectionCallback(DetectionCallback):
    """
    My detection callback
    """
    def on_detection(self, detection_dict, original_event):
        # Display the DXL topic that the event was received on
        print "Detection on topic: " + original_event.destination_topic

        # Dump the dictionary
        print json.dumps(detection_dict,
                         sort_keys=True, indent=4, separators=(',', ': '))

# Create the client
with DxlClient(config) as client:

    # Connect to the fabric
    client.connect()

    # Create the McAfee Threat Intelligence Exchange (TIE) client
    tie_client = TieClient(client)

    # Create detection callback
    detection_callback = MyDetectionCallback()

    # Register detection callback with the client
    tie_client.add_file_detection_callback(detection_callback)

    # Wait forever
    print "Waiting for detection events..."
    while True:
        time.sleep(60)
```

A derived class from `DetectionCallback` is defined which overrides the `on_detection` method to handle
detection events. When a detection occurs this method will display the topic that the event was received on and dump the detection details.

Once a connection is established to the DXL fabric, a `TieClient` instance is created which will be used to communicate with the TIE DXL services.

An instance of the derived callback is constructed and registered with the `add_file_detection_callback` and method to receive file detection events.

### Output

When a reputation change event is received the output should appear similar to the following:

```python
Reputation change on topic: /mcafee/event/tie/file/repchange/broadcast
{
    "hashes": {
        "md5": "f2c7bb8acc97f92e987a2d4087d01221",
        "sha1": "7eb0139d2175739b3ccb0d1110067820be6abd2b"
    },
    "newReputations": {
        "1": {
            "attributes": {
                "2120340": "0"
            },
            "createDate": 1480551590,
            "providerId": 1,
            "trustLevel": 0
        },
        "3": {
            "attributes": {
                "2101652": "0",
                "2102165": "1480551374",
                "2111893": "244",
                "2114965": "1",
                "2139285": "73183493944770750"
            },
            "createDate": 1480551374,
            "providerId": 3,
            "trustLevel": 99
        }
    },
    "oldReputations": {
        "1": {
            "attributes": {
                "2120340": "0"
            },
            "createDate": 1480551590,
            "providerId": 1,
            "trustLevel": 0
        },
        "3": {
            "attributes": {
                "2101652": "0",
                "2102165": "1480551374",
                "2111893": "244",
                "2114965": "1",
                "2139285": "73183493944770750"
            },
            "createDate": 1480551374,
            "providerId": 3,
            "trustLevel": 0
        }
    },
    "updateTime": 1481222923
}
```

The first line displays the DXL topic that the event was received on. In this particular case it is,
"`/mcafee/event/tie/file/repchange/broadcast`", which indicates that this is a _file_ reputation change event.

The _reputation change_ information is separated into 4 distinct sections:

**Hash values**

A `dict` (dictionary) of hashes that identify the file or certificate whose reputation has changed.

**New reputations**

The new _Reputations_ for the file or certificate whose reputation has changed as a Python `dict` (dictionary).

**Old reputations**

The previous _Reputations_ for the file or certificate whose reputation has changed as a Python `dict` (dictionary).

**Change time**

The time the reputation change occurred.
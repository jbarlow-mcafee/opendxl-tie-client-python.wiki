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

Once a connection is established to the DXL fabric, a `TieClient` instance is created.

An instance of the derived callback is constructed and registered with the `add_file_detection_callback` method to receive file detection events.

### Output

When a detection event is received the output should appear similar to the following:

```python
Detection on topic: /mcafee/event/tie/file/detection
{
    "agentGuid": "{68125cd6-a5d8-11e6-348e-000c29663178}",
    "detectionTime": 1481301796,
    "hashes": {
        "md5": "eb5e2b9dc51817a086d7b97eb52410ab",
        "sha1": "435dfd470f727437c7cb4f07cba1f9a1f4272656",
        "sha256": "414bb16b10ece2db2d8448cb9f313f80cb77c310ca0c19ee03c73cba0c16fedb"
    },
    "localReputation": 1,
    "name": "FOCUS_MALWARE2.EXE",
    "remediationAction": 5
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
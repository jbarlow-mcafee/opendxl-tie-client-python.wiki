This sample demonstrates registering a `FirstInstanceCallback` with the DXL fabric. The callback will receive _first instance_ events when files are encountered for the first time within the local enterprise.

The majority of the sample code is shown below:

### Sample Code

```python
class MyFirstInstanceCallback(FirstInstanceCallback):
    """
    My first instance callback
    """
    def on_first_instance(self, first_instance_dict, original_event):
        # Display the DXL topic that the event was received on
        print "First instance on topic: " + original_event.destination_topic

        # Dump the dictionary
        print json.dumps(first_instance_dict,
                         sort_keys=True, indent=4, separators=(',', ': '))

# Create the client
with DxlClient(config) as client:

    # Connect to the fabric
    client.connect()

    # Create the McAfee Threat Intelligence Exchange (TIE) client
    tie_client = TieClient(client)

    # Create first instance callback
    first_instance_callback = MyFirstInstanceCallback()

    # Register first instance callback with the client
    tie_client.add_file_first_instance_callback(first_instance_callback)

    # Wait forever
    print "Waiting for first instance events..."
    while True:
        time.sleep(60)
```

A derived class from `FirstInstanceCallback` is defined which overrides the `on_first_instance` method to handle
first instance events. When a new file is encountered within the local enterprise this method will display the topic that the event was received on and dump the first instance details.

Once a connection is established to the DXL fabric, a `TieClient` instance is created.

An instance of the derived callback is constructed and registered with the `add_file_first_instance_callback` method to receive file first instance events.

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
    "name": "TEST_MALWARE.EXE",
    "remediationAction": 5
}
```

The first line displays the DXL topic that the event was received on. In this particular case it is,
"`/mcafee/event/tie/file/detection`", which indicates that this is a _file_ detection event.

The following information is included in the _detection_ ``dict`` (dictionary):

* System the detection occurred on
* Time the detection occurred (Epoch time)
* File that triggered the detection (file name and associated hashes)
* Reputation value that was calculated locally which triggered the detection
* Remediation action that occurred in response to the detection

This sample demonstrates registering a `ReputationChangeCallback` with the
DXL fabric to receive _reputation change_ events sent by the _McAfee Threat Intelligence Exchange_ (TIE) DXL service
when the _reputation_ of a file or certificate changes.

The majority of the sample code is shown below:

### Sample Code

```python
class MyReputationChangeCallback(ReputationChangeCallback):
    """
    My reputation change callback
    """
    def on_reputation_change(self, rep_change_dict, original_event):
        # Display the DXL topic that the event was received on
        print "Reputation change on topic: " + original_event.destination_topic

        # Dump the dictionary
        print json.dumps(rep_change_dict,
                         sort_keys=True, indent=4, separators=(',', ': '))

# Create the client
with DxlClient(config) as client:

    # Connect to the fabric
    client.connect()

    # Create the McAfee Threat Intelligence Exchange (TIE) client
    tie_client = TieClient(client)

    # Create reputation change callback
    rep_change_callback = MyReputationChangeCallback()

    # Register callbacks with client to receive both file and certificate
    # reputation change events
    tie_client.add_file_reputation_change_callback(rep_change_callback)
    tie_client.add_certificate_reputation_change_callback(rep_change_callback)

    # Wait forever
    print "Waiting for reputation change events..."
    while True:
        time.sleep(60)
```

A derived class from `ReputationChangeCallback` is defined which overrides the `on_reputation_change` method to handle
reputation change events. When a reputation change event occurs this method will display the topic that the event was received on and dump the reputation change details.

Once a connection is established to the DXL fabric, a `TieClient` instance is created which will be used to communicate with the TIE DXL services.

An instance of the derived callback is constructed and registered with both the `add_file_reputation_change_callback` and `add_certificate_reputation_change_callback` methods to receive file and certificate reputation change events.

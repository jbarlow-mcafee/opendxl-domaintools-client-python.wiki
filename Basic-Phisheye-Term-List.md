This sample invokes and displays the results of a DomainTools "phisheye term list"
query via DXL.

See [PhishEye Term List Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#phisheye-term-list)
for more details.

The majority of the sample code is shown below:

### Sample Code

```python
# Create the client
with DxlClient(config) as dxl_client:

    # Connect to the fabric
    dxl_client.connect()

    logger.info("Connected to DXL fabric.")

    # Create client wrapper
    client = DomainToolsApiClient(dxl_client)

    # Invoke 'phisheye' method on service
    resp_dict = client.phisheye_term_list(True)

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response:\n{}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, a `DomainToolsApiClient`
instance is created which will be used to invoke remote commands on the
DomainTools API DXL service.

Next, the `phisheye_term_list()` method is invoked with a `bool` value of
`True`. The `bool` value indicates whether or not terms which have been
inactivated in user list should be included in responses. The `bool` value
is optional, defaulting to `False`.

The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the PhishEye term list query.

From the DomainTools
[PhishEye Term List Documentation](https://www.domaintools.com/resources/api-documentation/phisheye/):

> This provides a list of terms that are set up for this account. The PhishEye
API is only available via our Enterprise Solutions team, and is not included in
a membership.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "terms": [
            {
                "term": "apple",
                "active": true,
                "user_monitor_count": 2
            },
            {
                "term": "chevrolet",
                "active": true,
                "user_monitor_count": 1
            },
            {
                "term": "yahoo",
                "active": false,
                "user_monitor_count": 1
            }
        ]
    }
}
```

The received results are displayed.

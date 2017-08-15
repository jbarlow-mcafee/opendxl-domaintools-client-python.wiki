This sample invokes and displays the results of a DomainTools "IP monitor"
query via DXL.

See [IP Monitor Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#ip-monitor)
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

    # Invoke 'ip_monitor' method on service
    resp_dict = client.ip_monitor("77.55.53.233")

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response:\n{}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, a `DomainToolsApiClient`
instance is created which will be used to invoke remote commands on the
DomainTools API DXL service.

Next, the `ip_monitor()` method is invoked with a domain name.
        
The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the IP monitor query.

From the DomainTools
[IP Monitor Documentation](https://www.domaintools.com/resources/api-documentation/ip-monitor/):

> The IP Monitor API searches the daily activity of all our monitored TLDs on
any given IP address. New, Deleted and Transferred domains records can be
queried up to 6 days in the past.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "alerts": [],
        "date": "2017-07-18",
        "ip_address": "75.55.53.233",
        "limit": 1000,
        "page": 1,
        "page_count": 0,
        "total": "0"
    }
}
```

The received results are displayed.

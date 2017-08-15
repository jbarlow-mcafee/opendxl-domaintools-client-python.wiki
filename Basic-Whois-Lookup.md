This sample invokes and displays the results of a DomainTools "whois lookup"
query via DXL.

See [Whois Lookup Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#whois-lookup)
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

    # Invoke 'whois' method on service
    resp_dict = client.whois("domaintools.com")

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response:\n{}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, a `DomainToolsApiClient`
instance is created which will be used to invoke remote commands on the
DomainTools API DXL service.

Next, the `whois()` method is invoked with a domain name.

The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the whois lookup query.

From the DomainTools
[Whois Lookup Documentation](https://www.domaintools.com/resources/api-documentation/whois-lookup/):

> The Whois Lookup API provides the ownership record for a domain name or IP
address with basic registration details.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "name_servers": [
            "NS1.P09.DYNECT.NET",
            "NS2.P09.DYNECT.NET",
            "NS3.P09.DYNECT.NET",
            "NS4.P09.DYNECT.NET"
        ],
        "record_source": "domaintools.com",
        "registrant": "DOMAINTOOLS, LLC",
        "registration": {
            "created": "1998-08-02",
            "expires": "2018-08-01",
            "registrar": "ENOM, INC.",
            "statuses": [
                "clientTransferProhibited"
            ],
            "updated": "2017-07-03"
        },
        "whois": {
            "date": "2017-07-17",
            "record": "Domain Name: DOMAINTOOLS.COM\nRegistry Domain ID: 1697312_DOMAIN_COM-VRSN\nRegistrar"
        }
    }
}
```

The received results are displayed.

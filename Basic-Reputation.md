This sample invokes and displays the results of a DomainTools "reputation"
query via DXL.

See [Reputation Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#reputation)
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

    # Invoke 'reputation' method on service
    resp_dict = client.reputation("domaintools.org")

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response:\n{}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, a `DomainToolsApiClient`
instance is created which will be used to invoke remote commands on the
DomainTools API DXL service.

Next, the `reputation()` method is invoked with a domain name.

The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the reputation query.

From the DomainTools
[Reputation Documentation](https://www.domaintools.com/resources/api-documentation/reputation/):

> Provides a risk score for the domain. The Reputation API is only available via
our Enterprise Solutions team, and is not included in a membership.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "domain": "domaintools.com",
        "risk_score": 0
    }
}
```

The received results are displayed.

This sample invokes and displays the results of a DomainTools "reverse whois"
query via DXL.

See [Reverse Whois Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#reverse-whois)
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

    # Invoke 'reverse_whois' method on service
    resp_dict = client.reverse_whois(["DomainTools LLC", "Seattle"],
                                     exclude=["Dont", "Want", "This", "One"])

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response:\n{}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, a `DomainToolsApiClient`
instance is created which will be used to invoke remote commands on the
DomainTools API DXL service.

Next, the `reverse_whois()` method is invoked with a `list` of search terms and
a `list` of words which cannot appear in any Whois record returned in the result
set. Note that the `exclude` argument is optional. If the search only requires
one term, each argument could be specified as a `str`, for example:

```python
# Invoke 'reverse_whois' method on service
resp_dict = client.reverse_whois("DomainTools LLC")
```

The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the reverse whois query.

From the DomainTools
[Reverse Whois Documentation](https://www.domaintools.com/resources/api-documentation/reverse-whois/):

> The Reverse Whois API provides a list of domain names that share the same
Registrant Information.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "domain_count": {
            "current": 338,
            "historic": 449
        },
        "report_price": {
            "current": 299,
            "historic": 299
        }
    }
}
```

The received results are displayed.

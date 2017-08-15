This sample invokes and displays the results of a DomainTools "domain
suggestions" query via DXL.

See [Domain Suggestions Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#domain-suggestions)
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

    # Invoke 'domain_suggestions' method on service
    resp_dict = client.domain_suggestions(["domain", "tools"])

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response:\n{}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, a `DomainToolsApiClient`
instance is created which will be used to invoke remote commands on the
DomainTools API DXL service.

Next, the `domain_suggestions()` method is invoked with a `list` of search terms. 
If the search only requires one term, the argument could be specified as a
`str`, for example:

```python
resp_dict = client.domain_suggestions("domaintools")
```
        
The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the domain suggestions query.

From the DomainTools
[Domain Suggestions Documentation](https://www.domaintools.com/resources/api-documentation/domain-suggestions/):

> The Domain Suggestions API provides a list of domain names that are similar to
the words in a query string. It has a bias toward available domains and provides
suggestions for .com, .net, .org, .info, .biz, and .us top level domain names.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "query": "domain tools",
        "status_codes": {
            "d": "deleted and available again",
            "e": "on-hold (pending delete)",
            "g": "on-hold (redemption period)",
            "h": "on-hold (generic)",
            "p": "registered and parked or redirected",
            "q": "never registered before",
            "w": "registered and active website",
            "x": "registered and no website"
        },
        "suggestions": [
            {
                "domain": "domainfreetools",
                "status": "qqqqqq"
            },
            {
                "domain": "domainusatools",
                "status": "qqqqqq"
            }
        ],
        "tlds": [
            "COM",
            "NET",
            "ORG",
            "INFO",
            "BIZ",
            "US"
        ]
    }
}
```

The received results are displayed.

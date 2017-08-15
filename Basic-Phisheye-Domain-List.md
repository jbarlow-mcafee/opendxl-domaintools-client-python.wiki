This sample invokes and displays the results of a DomainTools "phisheye domain list"
query via DXL.

See [PhishEye Domain List Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#phisheye-domain-list)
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
    resp_dict = client.phisheye("apple")

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response:\n{}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, a `DomainToolsApiClient`
instance is created which will be used to invoke remote commands on the
DomainTools API DXL service.

Next, the `phisheye()` method is invoked with a search term.

The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the PhishEye domain list query.

From the DomainTools
[PhishEye Domain List Documentation](https://www.domaintools.com/resources/api-documentation/phisheye/):

> The PhishEye API provides programmatic access to daily monitor results from
the DomainTools PhishEye product. The PhishEye API is only available via our
Enterprise Solutions team, and is not included in a membership.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "term": "apple",
        "date": "2016-11-01",
        "domains": [
            {
                "domain": "firstexample-apple.com",
                "tld": "com",
                "created_date": "2016-10-30",
                "registrant_email": "somebody@example.com",
                "name_servers": [
                    "ns1.example.com",
                    "ns2.example.com"
                ],
                "registrar_name": "Some Registrar 1",
                "risk_score": 88
            },
            {
                "domain": "appeltypoexample.com",
                "tld": "com",
                "created_date": "2016-10-31",
                "registrant_email": "somebody2@example.com",
                "ip_addresses": [
                    {
                        "ip": "192.0.2.100",
                        "country_code": "US"
                    },
                    {
                        "ip": "192.0.2.101",
                        "country_code": "US"
                    }
                ],
                "name_servers": [
                    "ns57.domaincontrol.com",
                    "ns58.domaincontrol.com"
                ],
                "registrar_name": "GoDaddy.com, LLC",
                "risk_score": 24
            },
            {
                "domain": "thirdexample-apple.ru",
                "tld": "ru",
                "created_date": "2014-09-23",
                "registrant_email": "somebody3@example.com",
                "registrar_name": "1API GmbH",
                "risk_score": 33
            }
        ]
    }
}
```

The received results are displayed.

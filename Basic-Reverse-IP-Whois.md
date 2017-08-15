This sample invokes and displays the results of a DomainTools "reverse IP whois"
query via DXL.

See [Reverse IP Whois Documentation](https://github.com/opendxl/opendxl-domaintools-service-python/wiki/Service-Methods#reverse-ip-whois)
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

    # Invoke 'reverse_ip_whois' method on service for a free text query
    resp_dict = client.reverse_ip_whois(query=["google", "search"])

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response for free text query:\n{}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))

    # Invoke 'reverse_ip_whois' method on service for an ip query
    resp_dict = client.reverse_ip_whois(ip="127.0.0.1")

    # Print out the response (convert dictionary to JSON for pretty printing)
    print("Response for ip query:\n{}".format(
        MessageUtils.dict_to_json(resp_dict, pretty_print=True)))
```

Once a connection is established to the DXL fabric, a `DomainToolsApiClient`
instance is created which will be used to invoke remote commands on the
DomainTools API DXL service.

Next, the `reverse_ip_whois()` method is invoked in two different ways:

* With a `list` of free text query terms. If the search only requires one term,
  the argument could be specified as a `str`.
* With an `ip` address.

Either the free text query terms or an IP address, but not both, must be
specified.

The final step is to display the contents of the returned dictionary (`dict`)
which contains the results of the reverse IP whois query.

From the DomainTools
[Reverse IP Whois Documentation](https://www.domaintools.com/resources/api-documentation/reverse-ip-whois/):

> The Reverse IP Whois API provides a list of IP ranges that are owned by an
Organization. You can enter an organization’s name and receive a list of all of
the organization’s currently owned IP ranges.

### Output

The output should appear similar to the following:

```json
{
    "response": {
        "ip_addresses": {
            "domain_count": 3,
            "domain_names": [
                "DOMAINTOOLS.COM",
                "WHOISAPI.COM",
                "WHOISSUGGEST.COM"
            ],
            "ip_address": "199.30.228.112"
        }
    }
}
```

The received results are displayed.

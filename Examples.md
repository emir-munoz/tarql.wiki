This page collects interesting examples of Tarql use, from the wild.

# Jindrich's example

This is a WHERE clause provided by Jindrich Mynarz from [his work on Open Data](https://github.com/opendatacz/USASpending2RDF/blob/master/mapping.sparql).

```
WHERE {
  # Mapping contract types
  VALUES (?contractactiontype ?class) {
    ("DO Delivery Order" pc:FrameworkAgreement)
    #("PO Purchase Order" )
    ("DCA Definitive Contract" pc:Contract)
    #("BPA Call Blanket Purchase Agreement" )
  }
  BIND("http://ld.opendata.cz/resource/usa-spending/" AS ?baseURI)

  # Mint URIs
  BIND(URI(CONCAT(?baseURI, "identifier/", ?unique_transaction_id)) AS ?transactionIdentifier)
  BIND(URI(CONCAT(?baseURI, "payment/", ?unique_transaction_id)) AS ?payment)
  BIND(URI(CONCAT(?baseURI, "contract/", ENCODE_FOR_URI(?piid))) AS ?contract)
  BIND(URI(CONCAT(?baseURI, "identifier/", ENCODE_FOR_URI(?piid))) AS ?contractIdentifier)
  BIND(URI(CONCAT(?baseURI, "tender/", SHA1(?vendorname))) AS ?awardedTender)
  BIND(URI(CONCAT(?baseURI, "business-entity/", ?dunsnumber)) AS ?awardedSupplier)
  BIND(URI(CONCAT(?baseURI, "identifier/", ?dunsnumber)) AS ?awardedSupplierIdentifier)
  BIND(URI(CONCAT(
    ?baseURI,
    "place/",
    SHA1(CONCAT(?streetaddress, ?city, ?state, ?zipcode, ?vendorcountrycode))
  )) AS ?awardedSupplierLocation)
  BIND(URI(CONCAT(
    ?baseURI,
    "postal-address/",
    SHA1(CONCAT(?streetaddress, ?city, ?state, ?zipcode, ?vendorcountrycode))
  )) AS ?awardedSupplierAddress)
  BIND(URI(CONCAT(?baseURI, "country/", SHA1(?vendorcountrycode))) AS ?awardedSupplierCountry)
  BIND(URI(CONCAT(?baseURI, "price-specification/", ?unique_transaction_id)) AS ?estimatedPrice) 
  BIND(URI(CONCAT(?baseURI, "contact-point/", SHA1(CONCAT(?phoneno, ?faxno)))) AS ?awardedSupplierContact)
  BIND(URI(CONCAT(
    ?baseURI,
    "place/",
    SHA1(CONCAT(?PlaceofPerformanceCity, ?pop_state_code, ?placeofperformancecountrycode, ?placeofperformancezipcode))
  )) AS ?contractLocation)
  BIND(URI(CONCAT(
    ?baseURI,
    "postal-address/",
    SHA1(CONCAT(?PlaceofPerformanceCity, ?pop_state_code, ?placeofperformancecountrycode, ?placeofperformancezipcode))
  )) AS ?contractAddress) 
  BIND(URI(CONCAT(?baseURI, "country/", SHA1(?placeofperformancecountrycode))) AS ?contractCountry)
  BIND(URI(CONCAT(?baseURI, "offering/", SHA1(?productorservicecode))) AS ?item)
  BIND(URI(CONCAT(?baseURI, "some-items/", SHA1(?productorservicecode))) AS ?includedProductOrService)
  BIND(URI(CONCAT(
    "http://purl.org/weso/pscs/naics/2012/resource/",
    IF(
      REGEX(?principalnaicscode, "(\\d+).*"),
      REPLACE(?principalnaicscode, "(\\d+).*", "$1"),
      SHA1(?principalnaicscode)
    )
  )) AS ?mainObject)
  BIND(URI(CONCAT(?baseURI, "business-entity/", SHA1(?contractingofficeagencyid))) AS ?contractingAuthority)
  BIND(REPLACE(?solicitationid, "^(\\s)?(\\S+)(\\s+$)?", "$2") AS ?solicitationIdentifierTemp)
  BIND(IF(
    (STRLEN(?solicitationIdentifierTemp) = 0) || (?solicitationIdentifierTemp = "NOT APPLICABLE"),
    BNODE(),
    URI(CONCAT(?baseURI, "identifier/", ENCODE_FOR_URI(?solicitationIdentifierTemp)))
  ) AS ?solicitationIdentifier)
  BIND(URI(CONCAT(?baseURI, "concept/", SHA1(?organizationaltype))) AS ?awardedSupplierClassification)
   
  # Process literals
  BIND(STRDT(?numberofoffersreceived, xsd:nonNegativeInteger) AS ?numberOfTenders)
  BIND(STRLANG(?descriptionofcontractrequirement, "en-US") AS ?description)
  BIND(STRLANG(?contractactiontype, "en-US") AS ?contractActionType)
  BIND(STRDT(REPLACE(
    ?currentcompletiondate,
    "(\\d{2})/(\\d{2})/(\\d{4})",
    "$3-$1-$2"
  ), xsd:date) AS ?estimatedEndDate)
  BIND(STRDT(REPLACE(
    ?ultimatecompletiondate,
    "(\\d{2})/(\\d{2})/(\\d{4})",
    "$3-$1-$2"
  ), xsd:date) AS ?actualEndDateTemp)
  BIND(IF(?actualEndDateTemp < xsd:date(now()), ?actualEndDateTemp, BNODE()) AS ?actualEndDate)
  BIND(STRDT(REPLACE(
    ?signeddate,
    "(\\d{2})/(\\d{2})/(\\d{4})",
    "$3-$1-$2"
  ), xsd:date) AS ?awardDate)
  BIND(STRDT(REPLACE(
    ?effectivedate,
    "(\\d{2})/(\\d{2})/(\\d{4})",
    "$3-$1-$2"
  ), xsd:date) AS ?startDate)
  BIND(STRDT(?obligatedamount, xsd:decimal) AS ?estimatedPriceValue)
  BIND(STRLANG(IF(
    REGEX(?principalnaicscode, "(\\d+):\\s(\\w+)"),
    REPLACE(?principalnaicscode, "(\\d+):\\s(\\w+)", "$2"),
    ?principalnaicscode
  ), "en-US") AS ?naicsLabel)
  BIND(IF(
    REGEX(?contractingofficeagencyid, "(\\d+):\\s(\\w+)"),
    REPLACE(?contractingofficeagencyid, "(\\d+):\\s(\\w+)", "$2"),
    ?contractingofficeagencyid
  ) AS ?contractingAuthorityLegalName)
  BIND(STRLANG(?organizationaltype, "en-US") AS ?classification) 
}
```
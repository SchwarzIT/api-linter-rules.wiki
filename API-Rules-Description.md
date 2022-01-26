Schwarz API custom rulesets depend heavily on [Spectral OAS Recommended Rules](https://meta.stoplight.io/docs/spectral/ZG9jOjExNw-open-api-rules#license-url). We consider them to be a very good starting point that we built our custom rules on top of it.

Below you´ll find a more semantic description about the API Documentation rulesets.

***

## API Documentation rules

### path-must-match-api-standards

* Rule to check if provided paths stick to API best practices (excluding the "well-known" paths)
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: DEACTIVATED - in discussion

```yml
path-must-match-api-standards:
  description: API Path must match company api uri standards
  message: "{{description}}; {{property}} incorrect. Example: /digital-twin/api/v1/products"
  severity: error
  resolved: false
  given: $.paths[?(!@property.match(/well-known/ig))~]
  then:
    function: pattern
    functionOptions:
      match: ^\/([a-z-]+)\/api\/(v[1-9])\/([a-z]+(\w+s\b.*))
```

### servers-must-match-api-standards

* Rule to check check if provided server urls stick to the API best practices (excluding the "well-known" paths)
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: DEACTIVATED - in discussion

```yml
servers-must-match-api-standards:
  description: Servers must match company api standards
  message: "{{description}}; {{property}}:{{value}} incorrect. Example: https://live.api.schwarz/digital-twin/api/v1/products"
  severity: error
  resolved: false
  given: "$.servers..url"
  then:
    function: pattern
    functionOptions:
      match: "^((http[s]?):\/\/)([a-z]+)([.+])api.schwarz"
```

### common-responses-unauthorized

* Rule to check if 401 response is implemented on all paths responses (excluding the "well-known" paths)
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
common-responses-unauthorized:
  description: Responses should contain common response - 401 (unauthorized)
  message: "{{description}}. Missing {{property}}"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]..responses
  then:
    - field: '401'
      function: truthy
```

### http-verbs-should-be-used

* Rule to check if a resource is implementing all intended HTTP verbs for a data source (excluding the "well-known" paths)
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
http-verbs-should-be-used:
  description: HTTP verbs should be used to express different actions or functions on a resource
  message: "{{description}}; The HTTP verb {{property}} is missing."
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]
  then:
    - field: get
      function: truthy
    - field: post
      function: truthy
    - field: put
      function: truthy
    - field: patch
      function: truthy
    - field: delete
      function: truthy
```

### no-http-verbs-in-resources

* Rule to check misuse of http verbs in url names (excluding the "well-known" paths)
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
no-http-verbs-in-resources:
  description: The HTTP URL should not be used to define different actions on a resource
  message: "{{description}}; {{property}} Instead use HTTP verbs to define actions on a resource. Example: PUT - /digital-twin/api/v1/products/42"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]~
  then:
    function: pattern
    functionOptions:
      notMatch: "\/(get|post|put|patch|delete)(\/|$)"
```

### description-is-mandatory

* Rule to check if every path is having a description field (excluding the "well-known" paths)
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
description-is-mandatory:
  description: Every route of an API should have a description
  message: "{{description}}; property: {{property}} is missing"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]
  then:
    - field: description
      function: truthy
```

### info-description

* Rule to check global description of provided API and it´s min length of 100chars
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
info-description:
  description: Every API must have a global description
  message: "OpenAPI object info `description` must be present and at least 100 chars long."
  severity: error
  given: $.info
  then:
    - field: description
      function: truthy
    - field: description
      function: length
      functionOptions:
        min: 100
```

### contact-information

* Rule to check if contact data for the provided API is in place
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
contact-information:
  description: Every API must have a contact containing name, email and a url
  message: "{{description}}; property {{property}} is missing"
  severity: error
  given: $.info.contact
  then:
    - field: name
      function: truthy
    - field: email
      function: truthy
    - field: url
      function: truthy
```

### path-description

* Rule to check if path has a description property (excluding the "well-known" paths)
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
path-description:
  description: Each path of an API must have a description
  message: "{{description}}; property `description` is missing for path {{path}}"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]
  then:
    - field: description
      function: truthy
```

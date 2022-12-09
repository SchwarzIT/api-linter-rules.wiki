Schwarz API custom rulesets depend heavily on [Spectral OAS Recommended Rules](https://meta.stoplight.io/docs/spectral/ZG9jOjExNw-open-api-rules#license-url). We consider them to be a very good starting point that we built our custom rules on top of it.

Below you'll find a more semantic description about the API Endpoint rulesets.

***

## API Endpoint rules

### common-responses-unauthorized

Rule to check if a 401 response is implemented on all paths responses

**Severities**

- Product API Severity Level: hint
- BFF API Severity Level: hint
- Legacy API Severity Level: hint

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

### must-define-example-schema

Rule to check that every DTO has at least one example

**Severities**

- Product API Severity Level: warn
- BFF API Severity Level: info
- Legacy API Severity Level: info

```yml
must-define-example-schema:
  description: Every DTO must define at least one example
  message: "{{description}}; DTO is lacking an example {{path}}"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]..content.*
  then:
    - function: xor
      functionOptions:
        properties:
          - example
          - examples
```

### must-have-content-type

Rule to check that every path response has a content type defined

**Severities**

- Product API Severity Level: warn
- BFF API Severity Level: info
- Legacy API Severity Level: info

```yml
must-have-content-type:
  description: Every response must specify its content type
  message: "{{description}}; property {{property}} is missing or not a valid content-type"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]..content
  then:
    - field: "@key"
      function: truthy
    - field: "@key"
      function: pattern
      functionOptions:
        match: "/"
```

### no-http-verbs-in-resources

Rule to check misuse of http verbs in url names

**Severities**

- Product API Severity Level: warn
- BFF API Severity Level: info
- Legacy API Severity Level: info

```yml
no-http-verbs-in-resources:
  description: The HTTP Verbs should not be used in the route path to define different actions on a resource
  message: "{{description}}; {{property}} Instead use HTTP verbs to define actions on a resource. Example: PUT - /digital-twin/api/v1/products/42"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]~
  then:
    function: pattern
    functionOptions:
      notMatch: \/(get|post|put|patch|delete)(\/|$)
```

### path-description-is-mandatory

Rule to check if every path has a description defined

**Severities**

- Product API Severity Level: warn
- BFF API Severity Level: info
- Legacy API Severity Level: info

```yml
path-description-is-mandatory:
  description: Every route of an API should have a description
  message: "{{description}}; property: {{property}} is missing"
  severity: error
  formats:
    - oas3
  given: $.paths[?(!@property.match(/well-known/ig))]
  then:
    - field: description
      function: truthy
```

### path-must-specify-tags

Rule to check if every path specifies at least one tag

**Severities**

- Product API Severity Level: warn
- BFF API Severity Level: info
- Legacy API Severity Level: info

```yml
path-must-specify-tags:
  description: Every route must specify at least one tag it belongs to
  message: "{{description}}; property tags is missing at: {{path}}"
  severity: error
  formats:
    - oas3
  given: $.paths[?(!@property.match(/well-known/ig))].*
  then:
    - field: tags
      function: truthy
    - field: tags
      function: length
      functionOptions:
        min: 1
```


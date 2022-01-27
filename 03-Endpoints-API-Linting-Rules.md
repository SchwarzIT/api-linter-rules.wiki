Schwarz API custom rulesets depend heavily on [Spectral OAS Recommended Rules](https://meta.stoplight.io/docs/spectral/ZG9jOjExNw-open-api-rules#license-url). We consider them to be a very good starting point that we built our custom rules on top of it.

Below you´ll find a more semantic description about the API Endpoints rulesets.

***

## API Endpoints rules

### common-responses-unauthorized

* Rule to check if 401 response is implemented on all paths responses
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

* Rule to check if a resource is implementing all intended HTTP verbs for a data source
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

* Rule to check misuse of http verbs in url names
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

### must-have-response-body

* Rule to check if every path with http status code of 200 or 201 has a response body defined
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
must-have-response-body:
  description: Every route returning a http status code of 200 or 201 should have a response body defined
  message: "{{description}}; property {{property}} is missing at path: {{path}}"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]..responses[200,201]
  then:
    - field: content
      function: truthy
    - field: description
      function: truthy
```

### must-have-content-type

* Rule to check if every path response has a defined content type
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
must-have-content-type:
  description: Every response should specify its content type
  message: "{{description}}; property {{property}} is missing or not a valid content-type"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]..content
  then:
    - field: "@key"
      function: pattern
      functionOptions:
        match: "/"
```

### must-define-example-schema

* Rule to check if every every DTO has at least one example as part of the
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
description: Every DTO should define at least one example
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

### path-must-specify-tags

* Rule to check if every path specifies at least one tag
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
path-must-specify-tags:
  description: Every route should specify at least one tag it belongs to
  message: "{{description}}; property tags is missing at: {{path}}"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))].*
  then:
    - field: tags
      function: length
      functionOptions:
        min: 1
```

### path-description-is-mandatory

* Rule to check if every path has a description defined
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
path-description-is-mandatory:
  description: Every route of an API should have a description
  message: "{{description}}; property: {{property}} is missing"
  severity: error
  given: $.paths[?(!@property.match(/well-known/ig))]
  then:
    - field: description
      function: truthy
```

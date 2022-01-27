Schwarz API custom rulesets depend heavily on [Spectral OAS Recommended Rules](https://meta.stoplight.io/docs/spectral/ZG9jOjExNw-open-api-rules#license-url). We consider them to be a very good starting point that we built our custom rules on top of it.

Below you´ll find a more semantic description about the API Documentation rulesets.

***

## API Documentation rules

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

### path-dto-reference

* Rule to check if DTO´s are used to specify the schema of a request or response
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (hint)
* Status: Activated

```yml
path-dto-reference:
  description: DTOs should be used to specify the schema of a request / response
  message: "{{description}}; property {{property}} is missing"
  severity: error
  given: $.components.schemas
  then:
    - function: length
      functionOptions:
        min: 1
```
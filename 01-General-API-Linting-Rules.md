Schwarz API custom rulesets depend heavily on [Spectral OAS Recommended Rules](https://meta.stoplight.io/docs/spectral/ZG9jOjExNw-open-api-rules#license-url). We consider them to be a very good starting point that we built our custom rules on top of it.

Below you´ll find a more semantic description about the API General rulesets.

***

## API General rules

### path-must-match-api-standards

* Rule to check if provided paths stick to API best practices
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (info)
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

* Rule to check check if provided server urls stick to the API best practices
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (info)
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

### must-have-path

* Rule to check if given API spec does have at least one path defined
* Product API Severity Level: 1 (warn)
* BFF API Severity Level: 2 (info)
* Legacy API Severity Level: 3 (info)
* Status: Activated

```yml
must-have-path:
  description: Every API must have at least one path
  message: "{{description}}; property `paths` is empty"
  severity: error
  given: $
  then:
    - field: paths
      function: length
      functionOptions:
        min: 1
```
Note that if you're using version 1.9.0 or earlier please refer to the [legacy](Usage_Legacy) documentation.

REST Assured is a Java DSL for simplifying testing of REST based services built on top of HTTP Builder. It supports POST, GET, PUT, DELETE, OPTIONS, PATCH and HEAD requests and can be used to validate and verify the response of these requests.

# Contents
1. [Path engines](#path-engines)
    1. [JSONPath with Jayway](#jsonpath-with-jayway)
1. [Static imports](#static-imports)
1. [Examples](#examples)
    1. [JSON Example](#example-1---json)
    1. [JSON Schema Validation](#json-schema-validation)
    1. [XML Example](#example-2---xml)
    1. [Advanced](#example-3---complex-parsing-and-validation)
        1. [XML](#xml-example)
        2. [JSON](#json-example)
    1. [De-serialization with Generics](#deserialization-with-generics)
    1. [Additional Examples](#additional-examples)
1. [Note on floats and doubles](#note-on-floats-and-doubles)
1. [Note on syntax](#note-on-syntax) ([syntactic sugar](#syntactic-sugar))
1. [Getting Response Data](#getting-response-data)
    1. [Extracting values from the Response after validation](#extracting-values-from-the-response-after-validation)
    1. [JSON (using JsonPath)](#json-using-jsonpath)
    1. [XML (using XmlPath)](#xml-using-xmlpath)
    1. [Single Path](#single-path)
    1. [Headers, cookies, status etc](#headers-cookies-status-etc)
        1. [Multi-value headers](#multi-value-headers)
        1. [Multi-value cookies](#multi-value-cookies)
        1. [Detailed Cookies](#detailed-cookies)
1. [Specifying Request Data](#specifying-request-data)
    1. [Invoking HTTP resources](#invoking-http-resources)
    1. [Parameters](#parameters)
    1. [Parameter Values That Aren't Strings](#parameter-values-that-arent-strings)
    1. [Multi-value Parameter](#multi-value-parameter)
    1. [No-value Parameter](#no-value-parameter)
    1. [Path Parameters](#path-parameters)
    1. [Cookies](#cookies)
    1. [Headers](#headers)
    1. [Content-Type](#content-type)
    1. [Request Body](#request-body)
1. [Verifying Response Data](#verifying-response-data)
    1. [Response Body](#response-body)
    1. [Cookies](#cookies-1)
    1. [Status](#status)
    1. [Headers](#headers-1)
    1. [Content-Type](#content-type-1)
    1. [Full body/content matching](#full-bodycontent-matching)
    1. [Use the response to verify other parts of the response](#use-the-response-to-verify-other-parts-of-the-response)
    1. [Measuring response time](#measuring-response-time)
1. [Authentication](#authentication)
    1. [Basic](#basic-authentication)
        1. [Preemptive](#preemptive-basic-authentication)
        1. [Challenged](#challenged-basic-authentication)
    1. [Digest](#digest-authentication)
    1. [Form](#form-authentication)
    1. [OAuth](#oauth)
        1. [OAuth1](#oauth-1)
        1. [OAuth2](#oauth-2)
1. [CSRF](#csrf)
    1. [Form Token](#csrf-form-token)
    1. [Header Token](#csrf-header-token)
    1. [Authentication](#csrf-and-authentication)
    1. [Prioritization](#csrf-prioritization)
    1. [Cookie Propagation](#csrf-cookie-propagation)
1. [Multi-part form data](#multi-part-form-data)
1. [Object Mapping](#object-mapping)
    1. [Jakarta EE](#jakarta-ee)
    1. [JAXB](#jaxb)
    1. [Serialization](#serialization)
        1. [Content-Type based Serialization](#content-type-based-serialization)
        1. [Create JSON from a HashMap](#create-json-from-a-hashmap)
        1. [Using an Explicit Serializer](#using-an-explicit-serializer)
    1. [Deserialization](#deserialization)
        1. [Content-Type based Deserialization](#content-type-based-deserialization)
        1. [Custom Content-Type Deserialization](#custom-content-type-deserialization)
        1. [Using an Explicit Deserializer](#using-an-explicit-deserializer)
    1. [Configuration](#configuration)
    1. [Custom](#custom)
1. Parsers
    1. [Custom](#custom-parsers)
    1. [Default](#default-parser)
1. [Default Values](#default-values)
1. [Specification Re-use](#specification-re-use)
    1. [Specifications and the static settings](#specifications-and-the-static-settings)
    1. [Querying RequestSpecification](#querying-requestspecification)
1. [Parallel tests](#parallel-tests)
    1. [Requests on other threads](#requests-on-other-threads)
    1. [JUnit 5](#junit-5)
    1. [Kotlin and Scala](#kotlin-and-scala)
1. [RestAssuredClient](#restassuredclient)
    1. [Creating a client](#creating-a-client)
    1. [Connections and cookies](#connections-and-cookies)
    1. [Clients and specifications](#clients-and-specifications)
    1. [Form authentication and CSRF with a client](#form-authentication-and-csrf-with-a-client)
1. [Filters](#filters)
    1. [Ordered Filters](#ordered-filters)
    1. [Response Builder](#response-builder)
1. [Logging](#logging)
    1. [Request Logging](#request-logging)
    1. [Response Logging](#response-logging)
    1. [Log if validation fails](#log-if-validation-fails)
    1. [Blacklist Headers from Logging](#blacklist-headers-from-logging)
1. [Root Path](#root-path)
    1. [Path Arguments](#path-arguments)
1. [Session Support](#session-support)
    1. [Session Filter](#session-filter)
1. [SSL](#ssl)
    1. [SSL invalid hostname](#ssl-invalid-hostname)
1. [URL Encoding](#url-encoding)
1. [Proxy Configuration](#proxy-configuration)
    1. [Static Proxy Configuration](#static-proxy-configuration)
    1. [Request Specification Proxy Configuration](#request-specification-proxy-configuration)
1. [Detailed configuration](#detailed-configuration)
    1. [Encoder Config](#encoder-config)
    1. [Decoder Config](#decoder-config)
    1. [Session Config](#session-config)
    1. [Redirect DSL](#redirect-dsl)
    1. [Connection Config](#connection-config)
    1. [JSON Config](#json-config)
    1. [HTTP Client Config](#http-client-config)
        1. [Writing your own HTTP client](#writing-your-own-http-client)
    1. [SSL Config](#ssl-config)
    1. [Param Config](#param-config)
    1. [Failure Config](#failure-config)
    1. [CSRF Config](#csrf-config)
1. [Spring Support](Spring#spring-support)
    1. [Spring Mock Mvc Module](Spring#spring-mock-mvc-module)
        1. [Bootstrapping RestAssuredMockMvc](Spring#bootstrapping-restassuredmockmvc)
        1. [Asynchronous Requests](Spring#asynchronous-requests)
        1. [Adding Request Post Processors](Spring#adding-request-post-processors)
        1. [Adding Result Handlers](Spring#adding-result-handlers)
        1. [Using Result Matchers](Spring#using-result-matchers)
        1. [Interceptors](Spring#interceptors)
        1. [Specifications](Spring#specifications)
        1. [Resetting RestAssuredMockMvc](Spring#resetting-restassuredmockmvc)
        1. [Parallel tests with RestAssuredMockMvc](Spring#parallel-tests-with-restassuredmockmvc)
        1. [Spring MVC Authentication](Spring#spring-mvc-authentication)
            1. [Using Spring Security Test](Spring#using-spring-security-test)
            1. [Injecting a User](Spring#injecting-a-user)
    1. [Spring Web Test Client Module](Spring#spring-web-test-client-module)
        1. [Bootstrapping RestAssuredWebTestClient](Spring#bootstrapping-restassuredwebtestclient)
        1. [Specifications](Spring#spring-web-test-client-specifications)
        1. [Resetting RestAssuredWebTestClient](Spring#resetting-restassuredwebtestclient)
        1. [Parallel tests with RestAssuredWebTestClient](Spring#parallel-tests-with-restassuredwebtestclient)
        1. [Kotlin Extension Module for Spring WebTest](Kotlin#kotlin-extension-module-for-spring-webtest)
    1. [Common Spring Module Documentation](Spring#common-spring-module-documentation)
        1. [Note on parameters](Spring#note-on-parameters)
1. [Scala](Scala)
    1. [Scala Extension Module](Scala#scala-extension-module)
    1. [Support Module](Scala#scala-support-module)
1. [Kotlin](Kotlin#kotlin)
    1. [Avoid Escaping "when" Keyword](Kotlin#avoid-escaping-when-keyword)
    1. [Kotlin Extension Module](Kotlin#kotlin-extension-module)
    1. [Kotlin Extension Module for Spring MockMvc](Kotlin#kotlin-extension-module-for-spring-mockmvc)
    1. [Kotlin Extension Module for Spring WebTest](Kotlin#kotlin-extension-module-for-spring-webtest)
1. [More Info](#more-info)

## Path engines ##

Since REST Assured 7.0.0, REST Assured doesn't include a path engine, and so no Groovy either. If your tests use paths, such as `body("lotto.lottoId", equalTo(5))`, `path(..)` or `extract().path(..)`, add GPath, the path syntax used throughout this page, or, for JSON, [JSONPath with Jayway](#jsonpath-with-jayway). It comes in two modules, `json-path-gpath` for JSON and `xml-path-gpath` for XML and HTML:

| You use | You need |
|---|---|
| A path on a JSON body: `body("a.b", ..)`, `path(..)`, `extract().path(..)`, `rootPath(..)` | `json-path-gpath` |
| A path on an XML or HTML body | `xml-path-gpath` |
| `jsonPath()` or [JsonPath](#json-using-jsonpath) | `json-path-gpath` |
| `xmlPath()`, `htmlPath()` or [XmlPath](#xml-using-xmlpath) | `xml-path-gpath` |
| Anything else, such as `statusCode(..)`, headers, cookies, `body(containsString(..))`, `hasXPath(..)`, [JSON Schema validation](#json-schema-validation) or deserialization with `as(..)` | Nothing |

The same goes for `RestAssuredMockMvc`, `RestAssuredWebTestClient` and the Kotlin and Scala extensions.

Maven:
```xml
<dependency>
      <groupId>io.rest-assured</groupId>
      <artifactId>json-path-gpath</artifactId>
      <version>7.0.0-RC1</version>
      <scope>test</scope>
</dependency>
<dependency>
      <groupId>io.rest-assured</groupId>
      <artifactId>xml-path-gpath</artifactId>
      <version>7.0.0-RC1</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
testImplementation 'io.rest-assured:json-path-gpath:7.0.0-RC1'
testImplementation 'io.rest-assured:xml-path-gpath:7.0.0-RC1'
```

Without a path engine, the first path fails with a message that names the dependency to add. `rest-assured-all` already contains both modules. Before 7.0.0, `rest-assured` includes them under their old names, `json-path` and `xml-path`, and `json-path-gpath` and `xml-path-gpath` resolve to those. See the [release notes](ReleaseNotes70#upgrading-to-70) for how to upgrade, and [Which module do I need](Modules) for the other modules.

### JSONPath with Jayway ###

Since REST Assured 7.0.0, you can also write JSON paths in [JSONPath](https://www.rfc-editor.org/rfc/rfc9535) instead, evaluated by [Jayway JsonPath](https://github.com/json-path/JsonPath), with `json-path-jayway`. It's for JSON only and doesn't need Groovy:

Maven:
```xml
<dependency>
      <groupId>io.rest-assured</groupId>
      <artifactId>json-path-jayway</artifactId>
      <version>7.0.0-RC1</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
testImplementation 'io.rest-assured:json-path-jayway:7.0.0-RC1'
```

```java
get("/lotto").then().body("$.lotto.winners[*].winnerId", hasItems(23, 54));
get("/store").then().body("$.store.book[?(@.price < 10)].title", hasItems("Sayings of the Century", "Moby Dick"));
```

The examples on the rest of this page are GPath. In JSONPath, a list needs `[*]`: GPath's `lotto.winners.winnerId` is `lotto.winners[*].winnerId`, and Jayway fails on the GPath form with a message that says so. Use filters such as `[?(@.price < 10)]` instead of GPath's closures. `jsonPath()` is GPath, so with Jayway use `JaywayPath.from(response.asString())`, which returns Jayway's `DocumentContext`.

With only `json-path-jayway` on the classpath, REST Assured uses it. With both `json-path-gpath` and `json-path-jayway`, it uses GPath and logs once that it does. Pick Jayway for all tests, a request or a specification with `JsonConfig.pathEngine(..)`:

```java
RestAssured.config = RestAssured.config().jsonConfig(jsonConfig().pathEngine(JsonPathEngine.JAYWAY));
given().config(config().jsonConfig(jsonConfig().pathEngine(JsonPathEngine.JAYWAY))). ..
new ResponseSpecBuilder().setConfig(config().jsonConfig(jsonConfig().pathEngine(JsonPathEngine.JAYWAY))). ..
```

Jayway logs through SLF4J. See the [release notes](ReleaseNotes70#jsonpath-with-jayway) for the supported Jayway versions, the differences from GPath and OSGi.

## Static imports ##

In order to use REST assured effectively it's recommended to statically import methods from the following classes:

```java
io.restassured.RestAssured.*
io.restassured.matcher.RestAssuredMatchers.*
org.hamcrest.Matchers.*
```

If you want to use [Json Schema](http://json-schema.org/) validation you should also statically import these methods:

```java
io.restassured.module.jsv.JsonSchemaValidator.*
```

Refer to [Json Schema Validation](#json-schema-validation) section for more info.

If you're using Spring MVC you can use the [spring-mock-mvc](Spring#spring-mock-mvc-module) module to unit test your Spring Controllers using the Rest Assured DSL. To do this statically import the methods from [RestAssuredMockMvc](http://static.javadoc.io/io.restassured/spring-mock-mvc/7.0.0-RC1/io/restassured/module/mockmvc/RestAssuredMockMvc.html) _instead_ of importing the methods from `io.restassured.RestAssured`:

```java
io.restassured.module.mockmvc.RestAssuredMockMvc.*
```
# Examples

## Example 1 - JSON ##
Assume that the GET request (to http://localhost:8080/lotto) returns JSON as:

```javascript
{
"lotto":{
 "lottoId":5,
 "winning-numbers":[2,45,34,23,7,5,3],
 "winners":[{
   "winnerId":23,
   "numbers":[2,45,34,23,3,5]
 },{
   "winnerId":54,
   "numbers":[52,3,12,11,18,22]
 }]
}
}
```

REST assured can then help you to easily make the GET request and verify the response. E.g. if you want to verify that lottoId is equal to 5 you can do like this:

```java
get("/lotto").then().body("lotto.lottoId", equalTo(5));
```
or perhaps you want to check that the winnerId's are 23 and 54:

```java
get("/lotto").then().body("lotto.winners.winnerId", hasItems(23, 54));
```

Note: `equalTo` and `hasItems` are Hamcrest matchers which you should statically import from `org.hamcrest.Matchers`.

Note that the "json path" syntax uses <a href='http://groovy-lang.org/processing-xml.html#_gpath'>Groovy's GPath</a> notation and is not to be confused with Jayway's <a href='https://github.com/jayway/JsonPath'>JsonPath</a> syntax.

### Returning floats and doubles as BigDecimal ###

You can configure Rest Assured and JsonPath to return BigDecimal's instead of float and double for Json Numbers. For example consider the following JSON document:

```javascript
{

    "price":12.12 

}
```

By default  you validate that price is equal to 12.12 as a float like this:

```java
get("/price").then().body("price", is(12.12f));
```

but if you like you can configure REST Assured to use a JsonConfig that returns all Json numbers as BigDecimal:

```java
given().
        config(RestAssured.config().jsonConfig(jsonConfig().numberReturnType(BIG_DECIMAL))).
when().
        get("/price").
then().
        body("price", is(new BigDecimal(12.12));
```

### JSON Schema validation ###

From version `2.1.0` REST Assured has support for [Json Schema](http://json-schema.org/) validation. For example given the following schema located in the classpath as `products-schema.json`:
```javascript
{
    "$schema": "http://json-schema.org/draft-04/schema#",
    "title": "Product set",
    "type": "array",
    "items": {
        "title": "Product",
        "type": "object",
        "properties": {
            "id": {
                "description": "The unique identifier for a product",
                "type": "number"
            },
            "name": {
                "type": "string"
            },
            "price": {
                "type": "number",
                "minimum": 0,
                "exclusiveMinimum": true
            },
            "tags": {
                "type": "array",
                "items": {
                    "type": "string"
                },
                "minItems": 1,
                "uniqueItems": true
            },
            "dimensions": {
                "type": "object",
                "properties": {
                    "length": {"type": "number"},
                    "width": {"type": "number"},
                    "height": {"type": "number"}
                },
                "required": ["length", "width", "height"]
            },
            "warehouseLocation": {
                "description": "Coordinates of the warehouse with the product",
                "$ref": "http://json-schema.org/geo"
            }
        },
        "required": ["id", "name", "price"]
    }
}
```
you can validate that a resource (`/products`) conforms with the schema:
```java
get("/products").then().assertThat().body(matchesJsonSchemaInClasspath("products-schema.json"));
```
`matchesJsonSchemaInClasspath` is statically imported from `io.restassured.module.jsv.JsonSchemaValidator` and it's recommended to statically import all methods from this class. However in order to use it you need to depend on the `json-schema-validator` module by adding the following dependency:
```xml
<dependency>
    <groupId>io.rest-assured</groupId>
    <artifactId>json-schema-validator</artifactId>
    <version>7.0.0-RC1</version>
</dependency>
```

Since REST Assured 7.0.0, the module validates with the [networknt json-schema-validator](https://github.com/networknt/json-schema-validator), which is built on Jackson 3, so the module brings Jackson 3 (`tools.jackson`). REST Assured prefers Jackson 3 for [object mapping](#object-mapping) when it's on the classpath, so if your tests use Jackson 2 to serialize and deserialize objects, pick it with `objectMapperConfig().defaultObjectMapperType(ObjectMapperType.JACKSON_2)`. See the [release notes](ReleaseNotes70#json-schema-validation-and-jackson-3).

### The java-json-tools validator ###

Draft-06, draft-07, 2019-09 and 2020-12 schemas are validated by the networknt json-schema-validator. Draft-04 schemas, and schemas without `$schema`, are validated by the [java-json-tools json-schema-validator](https://github.com/java-json-tools/json-schema-validator) if it's on the classpath, as before REST Assured 7.0.0, and otherwise by the networknt json-schema-validator, as draft-04. Draft-03 schemas, a `JsonSchemaFactory` and checked validation need the java-json-tools json-schema-validator. Since REST Assured 7.0.0 it's optional, so add it yourself:

```xml
<dependency>
    <groupId>com.github.java-json-tools</groupId>
    <artifactId>json-schema-validator</artifactId>
    <version>2.2.14</version>
    <scope>test</scope>
</dependency>
```

Gradle:

```groovy
testImplementation 'com.github.java-json-tools:json-schema-validator:2.2.14'
```

It brings Jackson 2 and Guava. Without it, a draft-03 schema fails with a `JsonSchemaValidationException` whose message says which dependency to add.

### JSON Schema Validation Settings ###

The java-json-tools json-schema-validator, which continues Francis Galiegue's `fge` library (its packages still start with `com.github.fge`), can be configured with a `JsonSchemaFactory`. This needs it on the classpath (see [The java-json-tools validator](#the-java-json-tools-validator)), and applies only to the schemas that it validates. For example:

```java
// Given
JsonSchemaFactory jsonSchemaFactory = JsonSchemaFactory.newBuilder().setValidationConfiguration(ValidationConfiguration.newBuilder().setDefaultVersion(DRAFTV4).freeze()).freeze();

// When
get("/products").then().assertThat().body(matchesJsonSchemaInClasspath("products-schema.json").using(jsonSchemaFactory));
```

The `using` method allows you to pass in a `jsonSchemaFactory` instance that REST Assured will use during validation. This allows fine-grained configuration for the validation.

The java-json-tools json-schema-validator also allows the validation to be `checked` or `unchecked`, which the networknt json-schema-validator ignores. By default REST Assured uses `checked` validation but if you want to change this you can supply an instance of [JsonSchemaValidatorSettings](http://static.javadoc.io/io.restassured/json-schema-validator/7.0.0-RC1/io/restassured/module/jsv/JsonSchemaValidatorSettings.html) to the matcher. For example:

```java
get("/products").then().assertThat().body(matchesJsonSchemaInClasspath("products-schema.json").using(settings().with().checkedValidation(false)));
```

Where the `settings` method is statically imported from the [JsonSchemaValidatorSettings](http://static.javadoc.io/io.restassured/json-schema-validator/7.0.0-RC1/io/restassured/module/jsv/JsonSchemaValidatorSettings.html) class.

### Choosing the JSON Schema version ###

As of REST Assured 6.1.0 the json-schema-validator module supports JSON Schema draft-06, draft-07, 2019-09 and 2020-12, alongside draft-03 and draft-04. Since REST Assured 7.0.0, draft-03 needs the [java-json-tools json-schema-validator](#the-java-json-tools-validator). You don't need to change anything to use the others. The module reads the `$schema` keyword in your schema and validates with that draft:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "status": { "const": "active" }
  },
  "required": ["status"]
}
```

```java
get("/accounts/1").then().assertThat().body(matchesJsonSchemaInClasspath("account-schema.json"));
```

Schemas that declare draft-04, or don't declare `$schema` at all, are validated as draft-04: by the java-json-tools json-schema-validator if it's on the classpath, as before, and otherwise by the networknt json-schema-validator. If your schemas leave out `$schema` and you want a newer draft, say which one:

```java
get("/accounts/1").then().body(matchesJsonSchemaInClasspath("account-schema.json").using(JsonSchemaVersion.DRAFT_2020_12));
```

or for all validations:

```java
JsonSchemaValidator.settings = settings().with().schemaVersion(JsonSchemaVersion.DRAFT_7);
```

A `$schema` declared in the schema always takes precedence over the configured version.

A few things to know:

* If a schema already declared draft-06 or later, older REST Assured versions quietly validated it with draft-04 rules and ignored newer keywords such as `const` and `if`/`then`/`else`. Those keywords are now checked, so a test that passed before can start failing because the response really doesn't match the schema.
* A custom `JsonSchemaFactory` and `checkedValidation` only apply to the schemas that the java-json-tools json-schema-validator validates: draft-03, and, when it's on the classpath, draft-04 and schemas without `$schema`.
* The two validators word their messages differently, so the message of a failed draft-04 validation changes when you add or remove the java-json-tools json-schema-validator.
* In 2019-09 and 2020-12, `format` (for example `"format": "email"`) is an annotation and isn't validated, as those specifications require.
* Relative `$ref`s work for schemas loaded from the classpath, a `File`, a URL or a URI. A schema passed as a String, InputStream or Reader has no location to resolve them against.

### Json Schema Validation with static configuration ###

Now imagine that you always want to use `unchecked` validation as well as setting the default json schema version to version 3. Instead of supplying this to all matchers throughout your code you can define it statically. For example:

```java
JsonSchemaValidator.settings = settings().with().jsonSchemaFactory(
        JsonSchemaFactory.newBuilder().setValidationConfiguration(ValidationConfiguration.newBuilder().setDefaultVersion(DRAFTV3).freeze()).freeze()).
        and().with().checkedValidation(false);

get("/products").then().assertThat().body(matchesJsonSchemaInClasspath("products-schema.json"));
```

Now any `matcher` method imported from [JsonSchemaValidator](http://static.javadoc.io/io.restassured/json-schema-validator/7.0.0-RC1/io/restassured/module/jsv/JsonSchemaValidatorSettings.html) will use `DRAFTV3` as default version and unchecked validation. Both settings need the [java-json-tools json-schema-validator](#the-java-json-tools-validator).

`JsonSchemaValidator.settings` is a standalone setting, shared by all threads. Neither the config of a request nor a [RestAssuredClient](#restassuredclient) changes it. To use other settings for one matcher, use `using(..)`, as in [JSON Schema Validation Settings](#json-schema-validation-settings).

To reset the `JsonSchemaValidator` to its default settings simply call the `reset` method:

```java
JsonSchemaValidator.reset();
```

### Json Schema Validation without REST Assured ###
You can also use the `json-schema-validator` module without depending on REST Assured. As long as you have a JSON document represented as a `String` you can do like this:

```java
import org.junit.Test;
import static io.restassured.module.jsv.JsonSchemaValidator.matchesJsonSchemaInClasspath;
import static org.hamcrest.MatcherAssert.assertThat;
 
public class JsonSchemaValidatorWithoutRestAssuredTest {
 
 
    @Test public void
    validates_schema_in_classpath() {
        // Given
        String json = ... // Greeting response
 
        // Then
        assertThat(json, matchesJsonSchemaInClasspath("greeting-schema.json"));
    }
}
```

Refer to the [getting started](GettingStarted) page for more info on this.

### Anonymous JSON root validation ###

A JSON document doesn't necessarily need a named root attribute. This is for example valid JSON:

```javascript
[1, 2, 3]
```

An anonymous JSON root can be verified by using `$` or an empty string as path. For example let's say that this JSON document is exposed from `http://localhost:8080/json` then we can validate it like this with REST Assured:

```java
when().
     get("/json").
then().
     body("$", hasItems(1, 2, 3)); // An empty string "" would work as well
```

## Example 2 - XML ##
XML can be verified in a similar way. Imagine that a POST request to `http://localhost:8080/greetXML` returns:
```xml
<greeting>
   <firstName>{params("firstName")}</firstName>
   <lastName>{params("lastName")}</lastName>
</greeting>
```
i.e. it sends back a greeting based on the firstName and lastName parameter sent in the request. You can easily perform and verify e.g. the firstName with REST assured:
```java
given().
         parameters("firstName", "John", "lastName", "Doe").
when().
         post("/greetXML").
then().
         body("greeting.firstName", equalTo("John")).
```
If you want to verify both firstName and lastName you may do like this:
```java
given().
         parameters("firstName", "John", "lastName", "Doe").
when().
         post("/greetXML").
then().
         body("greeting.firstName", equalTo("John")).
         body("greeting.lastName", equalTo("Doe"));
```
or a little shorter:
```java
with().parameters("firstName", "John", "lastName", "Doe").when().post("/greetXML").then().body("greeting.firstName", equalTo("John"), "greeting.lastName", equalTo("Doe"));
```

See [this](http://groovy-lang.org/processing-xml.html#_gpath) link for more info about the syntax (it follows Groovy's [GPath](http://groovy-lang.org/processing-xml.html#_gpath) syntax).

### XML namespaces ###
To make body expectations take namespaces into account you need to declare the namespaces using the [io.restassured.config.XmlConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/XmlConfig.html). For example let's say that a resource called `namespace-example` located at `http://localhost:8080` returns the following XML:
```xml
<foo xmlns:ns="http://localhost/">
  <bar>sudo </bar>
  <ns:bar>make me a sandwich!</ns:bar>
</foo>
```

You can then declare the `http://localhost/` uri and validate the response:
```java
given().
        config(RestAssured.config().xmlConfig(xmlConfig().declareNamespace("test", "http://localhost/"))).
when().
         get("/namespace-example").
then().
         body("foo.bar.text()", equalTo("sudo make me a sandwich!")).
         body(":foo.:bar.text()", equalTo("sudo ")).
         body("foo.test:bar.text()", equalTo("make me a sandwich!"));
```

The path syntax follows Groovy's XmlSlurper syntax. Note that in versions prior to 2.6.0 the path syntax was *not* following Groovy's XmlSlurper syntax. Please see [release notes](https://github.com/rest-assured/rest-assured/wiki/ReleaseNotes26#non-backward-compatible-changes) for versin 2.6.0 to see how the previous syntax looked like.

### XPath ###

You can also verify XML responses using x-path. For example:

```java
given().parameters("firstName", "John", "lastName", "Doe").when().post("/greetXML").then().body(hasXPath("/greeting/firstName", containsString("Jo")));
```

or

```java
given().parameters("firstName", "John", "lastName", "Doe").post("/greetXML").then().body(hasXPath("/greeting/firstName[text()='John']"));
```

To use namespaces in the XPath expression you need to enable them in the configuration, for example:
```java
given().
        config(RestAssured.config().xmlConfig(xmlConfig().with().namespaceAware(true))).
when().
         get("/package-db-xml").
then().
         body(hasXPath("/db:package-database", namespaceContext));
```

Where `namespaceContext` is an instance of [javax.xml.namespace.NamespaceContext](http://docs.oracle.com/javase/7/docs/api/javax/xml/namespace/NamespaceContext.html).

### Schema and DTD validation ###

XML response bodies can also be verified against an XML Schema (XSD) or DTD.

#### XSD example

```java
get("/carRecords").then().assertThat().body(matchesXsd(xsd));
```

#### DTD example

```java
get("/videos").then().assertThat().body(matchesDtd(dtd));
```

The <code>matchesXsd</code> and <code>matchesDtd</code> methods are Hamcrest matchers which you can import from <a href="http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/matcher/RestAssuredMatchers.html">io.restassured.matcher.RestAssuredMatchers</a>.<br>
</p>

## Example 3 - Complex parsing and validation ##
This is where REST Assured really starts to shine! Since REST Assured's JsonPath and XmlPath use Groovy's GPath, it can be really beneficial to take advantage of Groovy’s collection API. Let’s begin by looking at an example in Groovy:

```groovy
def words = ['ant', 'buffalo', 'cat', 'dinosaur']
def wordsWithSizeGreaterThanFour = words.findAll { it.length() > 4 }
```

At the first line we simply define a list with some words but the second line is more interesting. 
Here we search the words list for all words that are longer than 4 characters by calling the findAll with a Groovy closure. 
The closure has an implicit variable called `it` which represents the current item in the list. 
The result is a new list, `wordsWithSizeGreaterThanFour`, containing `buffalo` and `dinosaur`. 

There are other interesting methods that we can use on collections in Groovy as well, for example:

* `find` – finds the first item matching a closure predicate
* `collect` – collect the return value of calling a closure on each item in a collection
* `sum` – Sum all the items in the collection
* `max`/`min` – returns the max/min values of the collection

So how do we take advantage of this when validating our XML or JSON responses with REST Assured?

### XML Example

Let’s say we have a resource at `http://localhost:8080/shopping` that returns the following XML:

```xml
<shopping>
      <category type="groceries">
        <item>Chocolate</item>
        <item>Coffee</item>
      </category>
      <category type="supplies">
        <item>Paper</item>
        <item quantity="4">Pens</item>
      </category>
      <category type="present">
        <item when="Aug 10">Kathryn's Birthday</item>
      </category>
</shopping>
```

Let’s also say we want to write a test that verifies that the category of type groceries has items Chocolate and Coffee. In REST Assured it can look like this:

```java
when().
       get("/shopping").
then().
       body("shopping.category.find { it.@type == 'groceries' }.item", hasItems("Chocolate", "Coffee"));
```

What's going on here? First of all the XML path `shopping.category` returns a list of all categories. 
On this list we invoke a function, `find`, to return the single category that has the XML attribute, `type`, equal to `groceries`. 
On this category we then continue by getting all the items associated with this category. 
Since there are more than one item associated with the groceries category a list will be returned and we verify this list against the `hasItems` Hamcrest matcher.

But what if you want to get the items and not validate them against a Hamcrest matcher? For this purpose you can use [XmlPath](http://static.javadoc.io/io.rest-assured/xml-path-gpath/7.0.0-RC1/io/restassured/path/xml/XmlPath.html):

```java
// Get the response body as a String
String response = get("/shopping").asString();
// And get the groceries from the response. "from" is statically imported from the XmlPath class
List<String> groceries = from(response).getList("shopping.category.find { it.@type == 'groceries' }.item");
```

If the list of groceries is the only thing you care about in the response body you can also use a [shortcut](#single-path):

```java
// Get the response body as a String
List<String> groceries = get("/shopping").path("shopping.category.find { it.@type == 'groceries' }.item");
```

#### Depth-first search

It's actually possible to simplify the previous example even further:

```java
when().
       get("/shopping").
then().
       body("**.find { it.@type == 'groceries' }", hasItems("Chocolate", "Coffee"));
```

`**` is a shortcut for doing depth first searching in the XML document. 
We search for the first node that has an attribute named `type` equal to "groceries". Notice also that we don't end the XML path with "item". 
The reason is that `toString()` is called automatically on the category node which returns a list of the item values.

### JSON Example

Let's say we have a resource at `http://localhost:8080/store` that returns the following JSON document:

```javascript
{  
   "store":{  
      "book":[  
         {  
            "author":"Nigel Rees",
            "category":"reference",
            "price":8.95,
            "title":"Sayings of the Century"
         },
         {  
            "author":"Evelyn Waugh",
            "category":"fiction",
            "price":12.99,
            "title":"Sword of Honour"
         },
         {  
            "author":"Herman Melville",
            "category":"fiction",
            "isbn":"0-553-21311-3",
            "price":8.99,
            "title":"Moby Dick"
         },
         {  
            "author":"J. R. R. Tolkien",
            "category":"fiction",
            "isbn":"0-395-19395-8",
            "price":22.99,
            "title":"The Lord of the Rings"
         }
      ]
   }
}
```

#### Example 1
As a first example let's say we want to make the request to "/store" and assert that the titles of the books with a price less than 10 are "Sayings of the Century" and "Moby Dick":

```java
when().
       get("/store").
then().
       body("store.book.findAll { it.price < 10 }.title", hasItems("Sayings of the Century", "Moby Dick"));
```

Just as in the XML examples above we use a closure to find all books with a price less than 10 and then return the titles of all the books. 
We then use the `hasItems` matcher to assert that the titles are the ones we expect. Using [JsonPath](http://static.javadoc.io/io.rest-assured/json-path-gpath/7.0.0-RC1/io/restassured/path/json/JsonPath.html) we can return the titles instead:

```java
// Get the response body as a String
String response = get("/store").asString();
// And get all books with price < 10 from the response. "from" is statically imported from the JsonPath class
List<String> bookTitles = from(response).getList("store.book.findAll { it.price < 10 }.title");
```

#### Example 2
 Let's consider instead that we want to assert that the sum of the length of all author names are greater than 50. 
 This is a rather complex question to answer and it really shows the strength of closures and Groovy collections. 
 In REST Assured it looks like this:
 
 ```java
 when().
        get("/store");
 then().
        body("store.book.author.collect { it.length() }.sum()", greaterThan(50));
```

First we get all the authors (`store.book.author`) and invoke the collect method on the resulting list with the closure `{ it.length() }`. 
What it does is to call the `length()` method on each author in the list and returns the result to a new list. 
On this list we simply call the `sum()` method to sum all the length's. 
The end result is `53` and we assert that it's greater than 50 by using the `greaterThan` matcher. 
But it's actually possible to simplify this even further. Consider the "[words](#example-3---complex-parsing-and-validation)" example again:

```groovy
def words = ['ant', 'buffalo', 'cat', 'dinosaur']
```

Groovy has a very handy way of calling a function for each element in the list by using the spread operator, `*`. For example:

```groovy
def words = ['ant', 'buffalo', 'cat', 'dinosaur']
assert [3, 6, 3, 8] == words*.length()
```

I.e. Groovy returns a new list with the lengths of the items in the words list. We can utilize this for the author list in REST Assured as well:

```java
when().
       get("/store");
then().
       body("store.book.author*.length().sum()", greaterThan(50)).
```

And of course we can use [JsonPath](http://static.javadoc.io/io.rest-assured/json-path-gpath/7.0.0-RC1/io/restassured/path/json/JsonPath.html) to actually return the result:

```java
// Get the response body as a string
String response = get("/store").asString();
// Get the sum of all author length's as an int. "from" is again statically imported from the JsonPath class
int sumOfAllAuthorLengths = from(response).getInt("store.book.author*.length().sum()");
// We can also assert that the sum is equal to 53 as expected.
assertThat(sumOfAllAuthorLengths, is(53));
```

## Deserialization with Generics

REST Assured 3.3.0 introduced the `io.restassured.mapper.TypeRef` class that allows you to de-serialize the response to a container with a generic type. For example let's say that you have a service that returns the following JSON for a GET request to `/products`:

```json
[
          {
              "id": 2,
              "name": "An ice sculpture",
              "price": 12.50,
              "tags": ["cold", "ice"],
              "dimensions": {
                  "length": 7.0,
                  "width": 12.0,
                  "height": 9.5
              },
              "warehouseLocation": {
                  "latitude": -78.75,
                  "longitude": 20.4
              }
          },
          {
              "id": 3,
              "name": "A blue mouse",
              "price": 25.50,
                  "dimensions": {
                  "length": 3.1,
                  "width": 1.0,
                  "height": 1.0
              },
              "warehouseLocation": {
                  "latitude": 54.4,
                  "longitude": -32.7
              }
          }
      ]
```

You can then extract the root list to a `List<Map<String, Object>>` (or a any generic container of choice) using the `TypeRef`:

```java
// Extract
List<Map<String, Object>> products = get("/products").as(new TypeRef<List<Map<String, Object>>>() {});

// Now you can do validations on the extracted objects:
assertThat(products, hasSize(2));
assertThat(products.get(0).get("id"), equalTo(2));
assertThat(products.get(0).get("name"), equalTo("An ice sculpture"));
assertThat(products.get(0).get("price"), equalTo(12.5));
assertThat(products.get(1).get("id"), equalTo(3));
assertThat(products.get(1).get("name"), equalTo("A blue mouse"));
assertThat(products.get(1).get("price"), equalTo(25.5));```
```

Note that currently this only works for JSON responses.

## Additional Examples ##
Micha Kops has written a really good blog with several examples (including code examples that you can checkout). You can read it [here](https://www.hascode.com/testing-restful-web-services-made-easy-using-the-rest-assured-framework/).

Also [Bas Dijkstra](https://www.linkedin.com/in/basdijkstra) has been generous enough to open source his REST Assured workshop. You can read more about this [here](http://www.ontestautomation.com/open-sourcing-my-workshop-an-experiment/) and you can try out, and contribute to, the exercises available in [his](https://github.com/basdijkstra/workshops/) github repository.

Bas has also made a nice introductory screencast to REST Assured, you can find it [here](https://testautomationu.applitools.com/automating-your-api-tests-with-rest-assured/). 


## Note on floats and doubles ##
Floating point numbers must be compared with a Java "float" primitive. For example, if we consider the following JSON object:

```javascript
{

    "price":12.12 

}
```
the following test will fail, because we compare with a "double" instead of a "float":

```java
get("/price").then().assertThat().body("price", equalTo(12.12));
```

Instead, compare with a float with:

```java
get("/price").then().assertThat().body("price", equalTo(12.12f));
```

## Note on syntax ##
When reading blogs about REST Assured you may see a lot of examples using the "given / expect / when" syntax, for example:
```java
given().
        param("x", "y").
expect().
        body("lotto.lottoId", equalTo(5)).
when().
        get("/lotto");
```

This is the so called "legacy syntax" which was the de facto way of writing tests in REST Assured 1.x. While this works fine it turned out to be quite confusing and annoying for many users. The reason for not using "given / when / then" in the first place was mainly technical. So prior to REST Assured 2.0 there was no support "given / when / then" which is more or less the standard approach when you're doing some kind of BDD-like testing. The "given / expect / when" approach still works fine in 2.0 and above but "given / when / then" reads better and is easier to understand for most people and is thus recommended in most cases. There's however one benefit of using the "given / expect / when" approach and that is that ALL expectation errors can be displayed at the same time which is not possible with the new syntax (since the expectations are defined last). This means that if you would have had multiple expectations in the previous example such as

```java
given().
        param("x", "y").
expect().
        statusCode(400).
        body("lotto.lottoId", equalTo(6)).
when().
        get("/lotto");
```

REST Assured will report that both the status code expectation and the body expectation are wrong. Rewriting this with the new syntax

```java
given().
        param("x", "y").
when().
        get("/lotto").
then().
        statusCode(400).
        body("lotto.lottoId", equalTo(6));
```

will only report an error at the first failed expectation / assertion (that status code was expected to be 400 but it was actually 200). You would have to re-run the test in order to catch the second error.

### Syntactic Sugar ###
Another thing worth mentioning is that REST Assured contains some methods that are only there for syntactic sugar. For example the "and" method which can add readability if you're writing everything in a one-liner, for example:

```java
given().param("x", "y").and().header("z", "w").when().get("/something").then().assertThat().statusCode(200).and().body("x.y", equalTo("z"));
```

This is the same thing as:

```java
given().
        param("x", "y").
        header("z", "w").
when().
        get("/something").
then().
        statusCode(200).
        body("x.y", equalTo("z"));
```

# Getting Response Data #
You can also get the content of a response. E.g. let's say you want to return the body of a get request to "/lotto". You can get it a variety of different ways:
```java
InputStream stream = get("/lotto").asInputStream(); // Don't forget to close this one when you're done
byte[] byteArray = get("/lotto").asByteArray();
String json = get("/lotto").asString();
```

## Extracting values from the Response after validation ##
You can extract values from the response or return the response instance itself after you've done validating the response by using the `extract` method. This is useful for example if you want to use values from the response in sequent requests. For example given that a resource called `title` returns the following JSON
```javascript
 {
     "title" : "My Title",
      "_links": {
              "self": { "href": "/title" },
              "next": { "href": "/title?page=2" }
           }
 }
```
and you want to validate that content type is equal to `JSON` and the title is equal to `My Title`
but you also want to extract the link to the `next` title to use that in a subsequent request. This is how:

```java
String nextTitleLink =
given().
        param("param_name", "param_value").
when().
        get("/title").
then().
        contentType(JSON).
        body("title", equalTo("My Title")).
extract().
        path("_links.next.href");

get(nextTitleLink). ..
```

You could also decide to instead return the entire response if you need to extract multiple values from the response:
```java
Response response = 
given().
        param("param_name", "param_value").
when().
        get("/title").
then().
        contentType(JSON).
        body("title", equalTo("My Title")).
extract().
        response(); 

String nextTitleLink = response.path("_links.next.href");
String headerValue = response.header("headerName");
```

## JSON (using JsonPath) ##
Once we have the response body we can then use the [JsonPath](http://static.javadoc.io/io.rest-assured/json-path-gpath/7.0.0-RC1/io/restassured/path/json/JsonPath.html) to get data from the response body:

```java
int lottoId = from(json).getInt("lotto.lottoId");
List<Integer> winnerIds = from(json).get("lotto.winners.winnerId");
```

Or a bit more efficiently:
```java
JsonPath jsonPath = new JsonPath(json).setRootPath("lotto");
int lottoId = jsonPath.getInt("lottoId");
List<Integer> winnerIds = jsonPath.get("winners.winnderId");
```

Note that you can use `JsonPath` standalone without depending on REST Assured, see [getting started guide](GettingStarted) for more info on this.

### JsonPath Configuration ###
You can configure object de-serializers etc for JsonPath by configuring it, for example:
```java
JsonPath jsonPath = new JsonPath(SOME_JSON).using(new JsonPathConfig("UTF-8"));
```

It's also possible to configure JsonPath statically so that all instances of JsonPath will shared the same configuration:

```java
JsonPath.config = new JsonPathConfig("UTF-8");
```

`JsonPath.config` is a standalone setting for the `JsonPath` instances you create, shared by all threads. It's never a setting of a request: the `jsonPath()` of a response, and the body expectations, use the config of the request, and a [RestAssuredClient](#restassuredclient) doesn't change `JsonPath.config`. To use another config for one `JsonPath`, use `using(..)` as above.

`getObject(..)` deserializes with the first of Jackson 3, Jackson 2, Gson, Johnzon and JSON-B (Yasson) on the classpath, like [object mapping](#object-mapping), unless the config picks one. Before REST Assured 7.0.0, it tried Jackson 2 before Jackson 3. To pick Jackson 2:

```java
JsonPath.config = new JsonPathConfig().defaultParserType(JsonParserType.JACKSON_2);
```

The `jsonPath()` of a response deserializes with the object mapper type of the `ObjectMapperConfig` of the request, set with `defaultObjectMapperType(..)`, so `response.jsonPath().getObject(..)` and `response.as(..)` use the same mapper. `JAXB` and `JAKARTA_EE` only map XML, so with them `jsonPath()` picks from the classpath.

You can read more about JsonPath at [this blog](http://www.jayway.com/2013/04/12/whats-new-in-rest-assured-1-8/).

Note that the JsonPath implementation uses <a href='http://groovy-lang.org/processing-xml.html#_gpath'>Groovy's GPath</a> syntax and is not to be confused with Jayway's <a href='https://github.com/jayway/JsonPath'>JsonPath</a> implementation.

## XML (using XmlPath) ##
You also have the corresponding functionality for XML using  [XmlPath](http://static.javadoc.io/io.rest-assured/xml-path-gpath/7.0.0-RC1/io/restassured/path/xml/XmlPath.html):

```java
String xml = post("/greetXML?firstName=John&lastName=Doe").andReturn().asString();
// Now use XmlPath to get the first and last name
String firstName = from(xml).get("greeting.firstName");
String lastName = from(xml).get("greeting.firstName");

// or a bit more efficiently:
XmlPath xmlPath = new XmlPath(xml).setRootPath("greeting");
String firstName = xmlPath.get("firstName");
String lastName = xmlPath.get("lastName");
```

Note that you can use `XmlPath` standalone without depending on REST Assured, see [getting started guide](GettingStarted) for more info on this.

### XmlPath Configuration ###
You can configure object de-serializers and charset for XmlPath by configuring it, for example:
```java
XmlPath xmlPath = new XmlPath(SOME_XML).using(new XmlPathConfig("UTF-8"));
```

It's also possible to configure XmlPath statically so that all instances of XmlPath will shared the same configuration:

```java
XmlPath.config = new XmlPathConfig("UTF-8");
```

Like `JsonPath.config`, `XmlPath.config` is a standalone setting, shared by all threads and never a setting of a request or a [RestAssuredClient](#restassuredclient). To use another config for one `XmlPath`, use `using(..)`.

You can read more about XmlPath at [this blog](http://www.jayway.com/2013/04/12/whats-new-in-rest-assured-1-8/).

### Parsing HTML with XmlPath ###

By configuring XmlPath with [compatibility mode](http://static.javadoc.io/io.rest-assured/xml-path-gpath/7.0.0-RC1/io/restassured/path/xml/XmlPath.CompatibilityMode.html) `HTML` you can also use the XmlPath syntax (Gpath) to parse HTML pages. For example if you want to extract the title of this HTML document:

```html
<html>
<head>
    <title>my title</title>
  </head>
  <body>
    <p>paragraph 1</p>
     <br>
    <p>paragraph 2</p>
  </body>
</html>
```

you can configure XmlPath like this:

```java
String html = ...
XmlPath xmlPath = new XmlPath(CompatibilityMode.HTML, html);
```

and then extract the title like this:

```java
xmlPath.getString("html.head.title"); // will return "mytitle"
```

In this example we've statically imported: `io.restassured.path.xml.XmlPath.CompatibilityMode.HTML`;

## Single path ##
If you only want to make a request and return a single path you can use a shortcut:
```java
int lottoId = get("/lotto").path("lotto.lottoid");
```

REST Assured will automatically determine whether to use JsonPath or XmlPath based on the content-type of the response. If no content-type is defined then REST Assured will try to look at the [default parser](#default-parser) if defined. You can also manually decide which path instance to use, e.g.

```java
String firstName = post("/greetXML?firstName=John&lastName=Doe").andReturn().xmlPath().getString("firstName");
```

Options are `xmlPath`, `jsonPath` and `htmlPath`.

Since REST Assured 6.2.0 the shortcut also works for HTML responses, for example `get("/page.html").path("html.head.title")`. Before, `path(..)` on an HTML response returned the `XmlPath` itself. Use `htmlPath()` to get an `XmlPath` for an HTML response.

## Headers, cookies, status etc ##

You can also get headers, cookies, status line and status code:
```java
Response response = get("/lotto");

// Get all headers
Headers allHeaders = response.getHeaders();
// Get a single header value:
String headerName = response.getHeader("headerName");

// Get all cookies as simple name-value pairs
Map<String, String> allCookies = response.getCookies();
// Get a single cookie value:
String cookieValue = response.getCookie("cookieName");

// Get status line
String statusLine = response.getStatusLine();
// Get status code
int statusCode = response.getStatusCode();
```

## Multi-value headers and cookies ##
A header and a cookie can contain several values for the same name.

### Multi-value headers ###
To get all values for a header you need to first get the [Headers](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/http/Headers.html) object from the [Response](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/response/Response.html) object. From the `Headers` instance you can get all values using the [Headers.getValues(<header name>)](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/http/Headers.html#getValues(java.lang.String)) method which returns a `List` with all header values.

### Multi-value cookies ###
To get all values for a cookie you need to first get the [Cookies](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/http/Cookies.html) object from the [Response](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/response/Response.html) object. From the `Cookies` instance you can get all values using the [Cookies.getValues(<cookie name>)](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/http/Cookies.html#getValues(java.lang.String)) method which returns a `List` with all cookie values.

## Detailed Cookies ##
If you need to get e.g. the comment, path or expiry date etc from a cookie you need get a [detailed cookie](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/http/Cookie.html) from REST Assured. To do this you can use the [Response.getDetailedCookie(java.lang.String)](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/response/ResponseOptions.html#getDetailedCookie-java.lang.String-) method. The detailed cookie then contains all attributes from the cookie.

You can also get all detailed response [cookies](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/http/Cookies.html) using the [Response.getDetailedCookies()](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/response/ResponseOptions.html#getDetailedCookies--) method.

# Specifying Request Data #

Besides specifying request parameters you can also specify headers, cookies, body and content type.

## Invoking HTTP resources ##

You typically perform a request by calling any of the "HTTP methods" in the [request specification](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/specification/RequestSpecification.html). For example:

```java
when().get("/x"). ..;
```

Where `get` is the HTTP request method.

As of REST Assured 3.0.0 you can use any HTTP verb with your request by making use of the [request](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/specification/RequestSpecification.html#request-java.lang.String-java.lang.String-) method.

```java
when().
       request("CONNECT", "/somewhere").
then().
       statusCode(200);
```

This will send a "connect" request to the server.

REST Assured 6.1.0 also supports the [HTTP QUERY method](https://datatracker.ietf.org/doc/draft-ietf-httpbis-safe-method-w-body/). QUERY works like GET, but the query goes in the request body. That's useful when the query is too large or too structured for the URL:

```java
given().
        contentType(ContentType.JSON).
        body(Map.of("status", "active", "limit", 10)).
when().
        query("/accounts/search").
then().
        statusCode(200).
        body("size()", is(10));
```

`query(..)` takes the same arguments as `get(..)` and `post(..)`, including path parameters, and it is also available in the Spring MockMvc and WebTestClient modules. As with POST, REST Assured doesn't automatically follow a 301, 302, 307 or 308 redirect for a QUERY request. A 303 redirect is followed with a GET, as the specification describes.

## Parameters ##
Normally you specify parameters like this:

```java
given().
       param("param1", "value1").
       param("param2", "value2").
when().
       get("/something");
```

REST Assured will automatically try to determine which parameter type (i.e. query or form parameter) based on the HTTP method. In case of GET query parameters will automatically be used and in case of POST form parameters will be used. In some cases it's however important to separate between form and query parameters in a PUT or POST. You can then do like this:

```java
given().
       formParam("formParamName", "value1").
       queryParam("queryParamName", "value2").
when().
       post("/something");
```

Parameters can also be set directly on the url:
```java
..when().get("/name?firstName=John&lastName=Doe");
```

For multi-part parameters please refer to the [Multi-part form data](#multi-part-form-data) section.

### Parameter values that aren't strings ###

REST Assured turns every parameter value into a string before it sends the request. Strings, numbers, booleans, enums, `UUID`s and similar simple types are sent using `toString()`. As of REST Assured 6.1.0, all `java.time` values are sent the same way, so you get ISO-8601 dates and times in the URL:

```java
given().
        pathParam("date", LocalDate.of(2024, 4, 10)).
        queryParam("since", Instant.parse("2024-04-10T10:15:30Z")).
when().
        get("/reports/{date}");
```

This sends `GET /reports/2024-04-10?since=2024-04-10T10%3A15%3A30Z`.

Any other object is serialized with the configured object mapper, such as Jackson, before it's sent. That lets you send a whole object as a JSON query parameter if your API expects one. If the object serializes to a plain JSON string, REST Assured drops the surrounding quotes. A typical case is a value object with a `@JsonValue` accessor:

```java
record UserId(UUID uuid) {
    @JsonValue
    public String toString() {
        return uuid.toString();
    }
}

given().
        pathParam("userId", new UserId(uuid)).
when().
        get("/users/{userId}");
```

This sends `/users/c2a5a7c4-587a-4f13-94f9-084ebfac5302`, not `/users/%22c2a5a7c4-...%22`. The same applies to header and cookie values. A `String` you pass yourself is always sent exactly as written, so a quoted ETag such as `header("If-None-Match", "\"abc\"")` keeps its quotes.

### Multi-value parameter ###
Multi-value parameters are parameters with more then one value per parameter name (i.e. a list of values per name). You can specify these either by using var-args:

```java
given().param("myList", "value1", "value2"). .. 
```

or using a list:

```java
List<String> values = new ArrayList<String>();
values.add("value1");
values.add("value2");

given().param("myList", values). .. 
```

### No-value parameter ###
You can also specify a query, request or form parameter without a value at all:
```java
given().param("paramName"). ..
```

### Path parameters ###
You can also specify so called path parameters in your request, e.g.
```java
post("/reserve/{hotelId}/{roomNumber}", "My Hotel", 23);
```

These kinds of path parameters are referred to "unnamed path parameters" in REST Assured since they are index based (`hotelId` will be equal to "My Hotel" since it's the first placeholder).

You can also use named path parameters:
```java
given().
        pathParam("hotelId", "My Hotel").
        pathParam("roomNumber", 23).
when(). 
        post("/reserve/{hotelId}/{roomNumber}").
then().
         ..
```

Path parameters makes it easier to read the request path as well as enabling the request path to easily be re-usable in many tests with different parameter values.

As of version 2.8.0 you can mix unnamed and named path parameters:

```java
given().
        pathParam("hotelId", "My Hotel").        
when(). 
        post("/reserve/{hotelId}/{roomNumber}", 23).
then().
         ..
```

Here `roomNumber` will be replaced with `23`.

Note that specifying too few or too many parameters will result in an error message. For advanced use cases you can add, change, remove (even redundant path parameters) from a [filter](#filters).

## Cookies ##
In its simplest form you specify cookies like this:
```java
given().cookie("username", "John").when().get("/cookie").then().body(equalTo("username"));
```

You can also specify a multi-value cookie like this:
```java
given().cookie("cookieName", "value1", "value2"). ..
```
This will create _two_ cookies, `cookieName=value1` and `cookieName=value2`.

You can also specify a detailed cookie using:
```java
Cookie someCookie = new Cookie.Builder("some_cookie", "some_value").setSecured(true).setComment("some comment").build();
given().cookie(someCookie).when().get("/cookie").then().assertThat().body(equalTo("x"));
```

or several detailed cookies at the same time:
```java
Cookie cookie1 = Cookie.Builder("username", "John").setComment("comment 1").build();
Cookie cookie2 = Cookie.Builder("token", 1234).setComment("comment 2").build();
Cookies cookies = new Cookies(cookie1, cookie2);
given().cookies(cookies).when().get("/cookie").then().body(equalTo("username, token"));
```

## Headers ##
```java
given().header("MyHeader", "Something").and(). ..
given().headers("MyHeader", "Something", "MyOtherHeader", "SomethingElse").and(). ..
```

You can also specify a multi-value headers like this:
```java
given().header("headerName", "value1", "value2"). ..
```
This will create _two_ headers, `headerName: value1` and `headerName: value2`.

#### Header Merging/Overwriting ####

By default headers are merged. So for example if you do like this:

```java
given().header("x", "1").header("x", "2"). ..
```

The request will contain two headers, "x: 1" and "x: 2". You can change in this on a per header basis in the [HeaderConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/HeaderConfig.html). For example:

```java
given().
        config(RestAssuredConfig.config().headerConfig(headerConfig().overwriteHeadersWithName("x"))).
        header("x", "1").
        header("x", "2").
when().
        get("/something").
...
```

This means that only one header, "x: 2", is sent to server.

## Content Type ##
```java
given().contentType(ContentType.TEXT). ..
given().contentType("application/json"). ..
```

You can also instruct Rest Assured to don't include any (default) content-type at all:

```java
given().noContentType(). ..
```

With `noContentType()` no Content-Type header is sent, also for a binary body or when an expected response content type is set. A `String` body or form parameters are sent as text in the default content charset (see [Encoder Config](#encoder-config)). Before REST Assured 6.2.0 a binary body got `Content-Type: */*`, and a `String` body failed unless an expected response content type was set.


## Request Body ##
```java
given().body("some body"). .. // Works for POST, PUT and DELETE requests
given().request().body("some body"). .. // More explicit (optional)
```

```java
given().body(new byte[]{42}). .. // Works for POST, PUT and DELETE
given().request().body(new byte[]{42}). .. // More explicit (optional)
```

You can also serialize a Java object to JSON or XML. Click [here](#serialization) for details.

# Verifying Response Data #
You can also verify status code, status line, cookies, headers, content type and body.
## Response Body ##
See Usage examples, e.g. [JSON](#example-1---json) or [XML](#example-2---xml).

You can also map a response body to a Java Object, click [here](#deserialization) for details.

## Cookies ##
```java
get("/x").then().assertThat().cookie("cookieName", "cookieValue"). ..
get("/x").then().assertThat().cookies("cookieName1", "cookieValue1", "cookieName2", "cookieValue2"). ..
get("/x").then().assertThat().cookies("cookieName1", "cookieValue1", "cookieName2", containsString("Value2")). ..
```

## Status ##
```java
get("/x").then().assertThat().statusCode(200). ..
get("/x").then().assertThat().statusLine("something"). ..
get("/x").then().assertThat().statusLine(containsString("some")). ..
```


## Headers ##

```java
get("/x").then().assertThat().header("headerName", "headerValue"). ..
get("/x").then().assertThat().headers("headerName1", "headerValue1", "headerName2", "headerValue2"). ..
get("/x").then().assertThat().headers("headerName1", "headerValue1", "headerName2", containsString("Value2")). ..
```

It's also possible to use a mapping function when validating headers. For example let's say you want to validate that the `Content-Length` header is less than 1000. You can then use a mapping function to first convert the header value to an int and then use an `Integer` before validating it with a Hamcrest matcher:

```java
get("/something").then().assertThat().header("Content-Length", Integer::parseInt, lessThan(1000));
```

## Content-Type ##
```java
get("/x").then().assertThat().contentType(ContentType.JSON). ..
```


## Full body/content matching ##

```java
get("/x").then().assertThat().body(equalTo("something")). ..
```

## Use the response to verify other parts of the response ##
You can use data from the response to verify another part of the response. For example consider the following JSON document returned from service x:
```javascript
{ "userId" : "some-id", "href" : "http://localhost:8080/some-id" }
```
You may notice that the "href" attribute ends with the value of the "userId" attribute. If we want to verify this we can implement a `io.restassured.matcher.ResponseAwareMatcher` and use it like this:
```java
get("/x").then().body("href", new ResponseAwareMatcher<Response>() {
                                  public Matcher<?> matcher(Response response) {
                                          return equalTo("http://localhost:8080/" + response.path("userId"));
                                  }
                       });
```

If you're using Java 8 you can use a lambda expression instead:

```java
get("/x").then().body("href", response -> equalTo("http://localhost:8080/" + response.path("userId"));
```

There are some predefined matchers that you can use defined in the `io.restassured.matcher.RestAssuredMatchers` (or `io.restassured.module.mockmvc.matcher.RestAssuredMockMvcMatchers` if using the spring-mock-mvc module). For example:
```java
get("/x").then().body("href", endsWithPath("userId"));
```
`ResponseAwareMatchers` can also be composed, either with another `ResponseAwareMatcher` or with a Hamcrest Matcher. For example:
```java
get("/x").then().body("href", and(startsWith("http:/localhost:8080/"), endsWithPath("userId")));
```

The `and` method is statically imported from `io.restassured.matcher.ResponseAwareMatcherComposer`.

You can use a `ResponseAwareMatcher` for headers too. For example, to check that the `Location` header of a newly created resource ends with the id in the response body:

```java
post("/users").then().header("Location", response -> endsWith("/users/" + response.path("id")));
```

As of REST Assured 6.1.0 the same works in a reusable response specification:

```java
ResponseSpecification created = new ResponseSpecBuilder().
        expectStatusCode(201).
        expectHeader("Location", response -> endsWith("/users/" + response.path("id"))).
        build();

post("/users").then().spec(created);
```

## Measuring Response Time ##

As of version 2.8.0 REST Assured has support measuring response time. For example:

```java
long timeInMs = get("/lotto").time()
```

or using a specific time unit:

```java
long timeInSeconds = get("/lotto").timeIn(SECONDS);
```

where `SECONDS` is just a standard `TimeUnit`. You can also validate it using the validation DSL:

```java
when().
      get("/lotto").
then().
      time(lessThan(2000L)); // Milliseconds
```

or

```java
when().
      get("/lotto").
then().
      time(lessThan(2L), SECONDS);
```

Please note that response time measurement should be performed when the JVM is hot! (i.e. running a response time measurement when only running a single test will yield erroneous results). Also note that you can only vaguely regard these measurments to correlate with the server request processing time (since the response time will include the HTTP round trip and REST Assured processing time among other things).

# Authentication #
REST assured also supports several authentication schemes, for example OAuth, digest, certificate, form and preemptive basic authentication. You can either set authentication for each request:
```java
given().auth().basic("username", "password"). ..
```

but you can also define authentication for all requests:
```java
RestAssured.authentication = basic("username", "password");
```
or you can use a [specification](#specification-re-use).

## Basic Authentication ##

There are two types of basic authentication, preemptive and "challenged basic authentication".

### Preemptive Basic Authentication ###
This will send the basic authentication credential even before the server gives an unauthorized response in certain situations, thus reducing the overhead of making an additional connection. This is typically what you want to use in most situations unless you're testing the servers ability to challenge. Example:

```java
given().auth().preemptive().basic("username", "password").when().get("/secured/hello").then().statusCode(200);
```

### Challenged Basic Authentication ###
When using "challenged basic authentication" REST Assured will not supply the credentials unless the server has explicitly asked for it. This means that REST Assured will make an additional request to the server in order to be challenged and then follow up with the same request once more but this time setting the basic credentials in the header.

```java
given().auth().basic("username", "password").when().get("/secured/hello").then().statusCode(200);
```

## Digest Authentication ##
Currently only "challenged digest authentication" is supported. Example:

```java
given().auth().digest("username", "password").when().get("/secured"). ..
```

## Form Authentication ##

[Form authentication](https://en.wikipedia.org/wiki/Form-based_authentication) is very popular on the internet. It's typically associated with a user filling out his credentials (username and password) on a webpage and then pressing a login button of some sort. A very simple HTML page that provide the basis for form authentication may look like this:
```html
<html>
  <head>
    <title>Login</title>
  </head>

  <body>
    <form action="j_spring_security_check" method="POST">
      <table>
        <tr><td>User:&nbsp;</td><td><input type='text' name='j_username'></td></tr>
        <tr><td>Password:</td><td><input type='password' name='j_password'></td></tr>
          <tr><td colspan='2'><input name="submit" type="submit"/></td></tr>
       </table>
        </form>
      </body>
 </html>
```

I.e. the server expects the user to fill-out the "j_username" and "j_password" input fields and then press "submit" to login. With REST Assured you can test a service protected by form authentication like this:

```java
given().
        auth().form("John", "Doe").
when().
        get("/formAuth");
then().
        statusCode(200);
```

While this may work it's not optimal. What happens when form authentication is used like this in REST Assured an additional request have to made to the server in order to retrieve the webpage with the login details. REST Assured will then try to parse this page and look for two input fields (with username and password) as well as the form action URI. This may work or fail depending on the complexity of the webpage. The form action is resolved like a browser does: a relative action is resolved against the URL of the login page (or its `<base href>`), and a missing or empty action posts to the URL of the login page. The path and query of the action are always posted to the host of the request. Before REST Assured 6.2.0 a relative action was resolved against the root, so `action="j_spring_security_check"` was posted to `/j_spring_security_check` wherever the login page was. If an additional field given to `FormAuthConfig.withAdditionalField(s)(..)` isn't on the login page, the request fails with an `IllegalArgumentException` that names the field.

Besides the request for the login page, form authentication can send a request for the CSRF token page, a request that follows a redirect (302) of the login page, and the login request itself. Since REST Assured 6.3.0 these requests use the config and the proxy of your request, so for example `relaxedHTTPSValidation()`, a key store or a proxy set on the request (or in a request specification) also applies to them. When REST Assured follows a 302 of the login page itself, it only sends the cookies of the login page along when the redirect goes to the same host. Since REST Assured 7.0.0 they start from the settings of the [client](#form-authentication-and-csrf-with-a-client) of your request, if it has one, and go to the base URI, port and base path of your request.

A better option is to supply the these details when setting up the form authentication. A form action given to `FormAuthConfig` is used as it is. In this case one could do:

```java
given().
        auth().form("John", "Doe", new FormAuthConfig("/j_spring_security_check", "j_username", "j_password")).
when().
        get("/formAuth");
then().
        statusCode(200);
```

This way REST Assured doesn't need to make an additional request and parse the webpage. There's also a predefined FormAuthConfig called `springSecurity` that you can use if you're using the default Spring Security properties:

```java
given().
        auth().form("John", "Doe", FormAuthConfig.springSecurity()).
when().
        get("/formAuth");
then().
        statusCode(200);
```

### CSRF ###
Today it's common for the server to supply a [CSRF](https://en.wikipedia.org/wiki/Cross-site_request_forgery) token with the response in order to avoid these kinds of attacks. REST Assured has support for automatically parsing and supplying the CSRF token to the server. In order for this to work REST Assured *must* make an additional request and parse (parts) of the website. 

REST Assured supports two ways of providing CSRF tokens to the server, either by submitting the CSRF token in a form, or as a header.

#### CSRF Form Token ####

Consider that we have a simple website that adds a user:

```html
<html>
<head>
<title>Add User</title>
</head>
<body>
<form action="/users" method="POST">
<table>
  <tr>
      <td>First Name:&nbsp;</td>
      <td><input type="text" name="firstName"></td>
  </tr>
  <tr>
      <td>Last Name:</td>
      <td><input type="text" name="lastName"></td>
  </tr>
  <tr>
      <td colspan="2"><input name="submit" type="submit"/></td>
  </tr>
</table>
<input type="hidden" name="_csrf" value="8adf2ea1-b246-40aa-8e13-a85fb7914341"/>
</form>
</body>
</html>
```

We can see that the form contains a `hidden` input field with a CSRF token. If we want to test posting a new user to `/users` we need to include this CSRF token in the request.
We can do this by doing:

```java
given().
        csrf("/users", "_csrf")
        formParam("firstName", "John")
        formParam("lastName", "Doe")
when().
        post("/users").
then().
        statusCode(200);
```

REST Assured will now first perform a `GET` request to `/users` (the first argument to the `csrf` method) and it expects the form to have a (hidden) input field named `_csrf` (second argument to the `csrf` method). REST Assured will then find `8adf2ea1-b246-40aa-8e13-a85fb7914341` and include it as a form paramter in the `POST` request to `/users`. 

Since `_csrf` is the default expect input field name for CSRF tokens in REST Assured, we could have skipped it and just do:

```java
given().
        csrf("/users")
        formParam("firstName", "John")
        formParam("lastName", "Doe")
when().
        post("/users").
then().
        statusCode(200);
```

which would work as well. You can configure the default CSRF form token name in the config, e.g. to change the default name to `_mycsrf` you can do: `RestAssured.config = RestAssuredConfig.config().csrfConfig(csrfConfig().with().csrfInputFieldName("_mycsrf"));`

The config also supports, among other things, to set a default resource to get CSRF token from for all requests.

Note that it's common to get the CSRF token from one resource but `POST` to another resource. Let's say that, in the example above, the "add user" form is located at `/users/form`, you can do:

```java
given().
        csrf("/users/form")
        formParam("firstName", "John")
        formParam("lastName", "Doe")
when().
        post("/users").
then().
        statusCode(200);
```

A relative path of the page with the CSRF token, as in `csrf("/users/form")` or `CsrfConfig.csrfTokenPath(..)`, is sent to the base URI, port and base path of the request, also with form authentication. For example, `given().baseUri("http://localhost:8081").csrf("/users/form")` fetches the token from `http://localhost:8081/users/form`. For a request sent to a full URL, such as `post("http://localhost:8081/users")`, give the page with the CSRF token as a full URL too. Before REST Assured 7.0.0, a relative path was sent to `RestAssured.baseURI`, `port` and `basePath`.

The request for the page with the CSRF token uses the config and the proxy of your request, so for example `relaxedHTTPSValidation()` or a proxy set on the request also applies to it. Before REST Assured 7.0.0, it was sent without them, except with form authentication.

#### CSRF Header Token ####

Besides sending CSRF tokens in forms, REST Assured also support sending a CSRF token in a header. For example, if you have a login page at `/login` that looks like this:

```html
<html>
<head>
  <title>Login</title>
  <meta name="_csrf_header" content="ab8722b1-1f23-4dcf-bf63-fb8b94be4107"/>
</head>
<body>
   ..
</body>
</html>
```
  
The csrf meta tag name is called `_csrf_header` (which is the default meta tag name used by REST Assured). You can do like this to POST to `/pageThatRequireHeaderCsrf` and make REST Assured include the CSRF token (`ab8722b1-1f23-4dcf-bf63-fb8b94be4107`) in a header called `X-CSRF-TOKEN`:

```java
given().
        csrf("/login").
when().
        post("/pageThatRequireHeaderCsrf").
then().
        statusCode(200);
```

You can configure a different the meta name (if it's not called `_csrf_header`) like this:

```java
given().
        config(RestAssuredConfig.config().csrfConfig(csrfConfig().csrfMetaTagName("_my_csrf_header"))).
        csrf("/login").
when().
        post("/pageThatRequireHeaderCsrf").
then().
        statusCode(200);
```

Additionally, you can change the header name:

```
given().
        config(RestAssuredConfig.config().csrfConfig(csrfConfig().csrfHeaderName("MyHeader"))).
        csrf("/login").
when().
        post("/pageThatRequireHeaderCsrf").
then().
        statusCode(200);
```

REST Assured will now send the CSRF token in a header called `MyHeader` instead of the default, `X-CSRF-TOKEN`.


#### CSRF and Authentication ###

The page you GET to extract the CSRF token might be protected by authentication. REST Assured automatically applies authentication to the CSRF resource as well if defined in the DSL. For example, let's say that the `/users` (see above) resources requires basic authentication for both GET and POST. You can then specify authentication as you normally would and this would be applied to the CSRF request as well:

```java
given().
        auth().preemptive().basic("username", "password")
        csrf("/users")
        formParam("firstName", "John")
        formParam("lastName", "Doe")
when().
        post("/users").
then().
        statusCode(200);
```

#### CSRF Prioritization ###

If the page you use to get the CSRF token both contains a header token _and_ a (different) CSRF form token you can instruct REST Assured which one to prioritize:

```java
given().config(RestAssuredConfig.config().csrfConfig(csrfConfig().csrfPrioritization(CsrfPrioritization.HEADER))). .. 
```

Change `CsrfPrioritization.HEADER` to `CsrfPrioritization.FORM` to prioritize form tokens instead.

#### CSRF Cookie Propagation ###

As of version 5.5.3, REST Assured automatically forwards the cookies from the GET request that returns the CSRF token and applies them to the "actual" request. These cookies will also be applied to the `CookieFilter` automatically (if configured) and [SessionFilter](#session-filter) (if configured). For example:
```java
given().
    csrf("/login").
    formParam("name", "My New Name").
when().
    post("/users/123").
then().
    statusCode(200);
```

Now the cookies returned from the GET request to login will be automatically applied to the POST to "/users/123".

If you have a CookieFilter defined for multiple requests, the cookies returned by GET to /login will be automatically stored in the CookieFilter and used in the second request. Use `cookieFilter.getCookies()` to see which cookies it has stored, and `cookieFilter.addCookie(cookie)` to add one yourself. A cookie you add needs a domain, for example `new Cookie.Builder("name", "value").setDomain("localhost").build()`.

```java
var cookieFilter = new CookieFilter()
given().
        filter(cookieFilter).
        csrf("/login").
        formParam("name", "My New Name").
when().
        post("/users/123").
then().
        statusCode(200);

given().
        filter(cookieFilter).
when().
        get("/users/123").
then().
        statusCode(200);
```

You can disable this behavior by setting automaticallyApplyCookies to false the csrf config:

```
given().
        config(config().csrfConfig(csrfConfig().automaticallyApplyCookies(false))).
        csrf("/login").
when().
        ...
```

## OAuth ##

Since REST Assured 7.0.0, OAuth 1 and OAuth 2 need no other dependency. Before, OAuth 1, and OAuth 2 with the token in the query string, needed [scribejava](https://github.com/scribejava/scribejava) (`com.github.scribejava:scribejava-apis`) on the classpath. You can remove it from your build if you added it for REST Assured. If you're using version 2.1.0 or older of REST Assured then please refer to the [legacy](Usage_Legacy#oauth) documentation.

### OAuth 1 ###
To use OAuth 1 authentication you can do:
```java
given().auth().oauth(consumerKey, consumerSecret, accessToken, secretToken). ..
```
REST Assured signs the request itself with HMAC-SHA1, as [RFC 5849](https://www.rfc-editor.org/rfc/rfc5849) describes, and puts the signature in the `Authorization` header. To put it in the query string instead, add `OAuthSignature.QUERY_STRING`:
```java
given().auth().oauth(consumerKey, consumerSecret, accessToken, secretToken, OAuthSignature.QUERY_STRING). ..
```

### OAuth 2 ###
Since version `2.5.0` you can use OAuth 2 authentication without depending on scribejava:
```java
given().auth().oauth2(accessToken). ..
```
This will put the OAuth2 `accessToken` in a header. To be more explicit you can also do:
```java
given().auth().preemptive().oauth2(accessToken). ..
```
There reason why `given().auth().oauth2(..)` still exists is for backward compatibility (they do the same thing). If you need to provide the OAuth2 token in a query parameter you can do like this:
```java
given().auth().oauth2(accessToken, OAuthSignature.QUERY_STRING). ..
```

## Custom Authentication ##
Rest Assured allows you to create custom authentication providers. You do this by implementing the `io.restassured.spi.AuthFilter` interface (preferably) and apply it as a [filter](#filters). For example let's say that your security consists of adding together two headers together in a new header called "AUTH" (this is of course not secure). Then you can do that like this (Java 8 syntax):
```java
given().
        filter((requestSpec, responseSpec, ctx) -> {
            String header1 = requestSpec.getHeaders().getValue("header1");
            String header2 = requestSpec.getHeaders().getValue("header2");
            requestSpec.header("AUTH", header1 + header2);
            return ctx.next(requestSpec, responseSpec);
        }).
when().
        get("/customAuth").
then().
  statusCode(200);
```

The reason why you want to use a `AuthFilter` and not `Filter` is that `AuthFilters` are automatically removed when doing `given().auth().none(). ..`.

You can also implement an authentication scheme. An `AuthenticationScheme` gets an `AuthenticationContext` that can set headers, answer Basic, Digest and NTLM challenges, sign with OAuth 1 and 2 and use a client certificate. It has a single method, so a lambda can be one:

```java
AuthenticationScheme apiKey = context -> context.header("X-Api-Key", "my-key");
RestAssured.authentication = apiKey;
```

Since REST Assured 7.0.0, `authenticate(HTTPBuilder)` is removed, and `ContextAuthenticationScheme`, which you implemented in 6.3.0, is deprecated, since it adds nothing to `AuthenticationScheme`. It's removed in REST Assured 8.0.0, and the OpenRewrite recipe `io.restassured.UpgradeToRestAssured7` changes it to `AuthenticationScheme` in Java code. See [Preparing for REST Assured 7.0](PreparingFor70#custom-authentication-schemes).

# Multi-part form data #
When sending larger amount of data to the server it's common to use the multipart form data technique. Rest Assured provide methods called `multiPart` that allows you to specify a file, byte-array, input stream or text to upload. In its simplest form you can upload a file like this:

```java
given().
        multiPart(new File("/path/to/file")).
when().
        post("/upload");
```

It will assume a control name called "file". In HTML the control name is the attribute name of the input tag. To clarify let's look at the following HTML form:

```html
<form id="uploadForm" action="/upload" method="post" enctype="multipart/form-data">
        <input type="file" name="file" size="40">
        <input type=submit value="Upload!">
</form>
```

The control name in this case is the name of the input tag with name "file". If you have a different control name then you need to specify it:

```java
given().
        multiPart("controlName", new File("/path/to/file")).
when().
        post("/upload");
```

It's also possible to supply multiple "multi-parts" entities in the same request:

```java
byte[] someData = ..
given().
        multiPart("controlName1", new File("/path/to/file")).
        multiPart("controlName2", "my_file_name.txt", someData).
        multiPart("controlName3", someJavaObject, "application/json").
when().
        post("/upload");
```

For more advanced use cases you can make use of the [MultiPartSpecBuilder](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/builder/MultiPartSpecBuilder.html). For example:

```java
Greeting greeting = new Greeting();
greeting.setFirstName("John");
greeting.setLastName("Doe");

given().
        multiPart(new MultiPartSpecBuilder(greeting, ObjectMapperType.JACKSON_2)
                .fileName("greeting.json")
                .controlName("text")
                .mimeType("application/vnd.custom+json").build()).
when().
        post("/multipart/json").
then().
        statusCode(200);
```

You can specify, among other things, the default `control name` and filename using the [MultiPartConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/MultiPartConfig.html). For example:

```java
given().config(config().multiPartConfig(multiPartConfig().defaultControlName("something-else"))). ..
```

This will configure the default control name to be "something-else" instead of "file".

For additional info refer to [this](http://blog.jayway.com/2011/09/15/multipart-form-data-file-uploading-made-simple-with-rest-assured/) blog post.

# Object Mapping #
REST Assured supports mapping Java objects to and from JSON and XML. For JSON you need to have either Jackson 3, Jackson 2, Gson, Johnzon or Yasson in the classpath and for XML you need Jakarta EE or JAXB.

## Jakarta EE ##

To use Jakarta EE for XML object mapping you need to include the following dependencies:

```xml
<dependency>
    <groupId>jakarta.xml.bind</groupId>
    <artifactId>jakarta.xml.bind-api</artifactId>
    <version>4.0.5</version>
</dependency>
<dependency>
    <groupId>org.glassfish.jaxb</groupId>
    <artifactId>jaxb-runtime</artifactId>
    <version>4.0.9</version>
</dependency>
```

Jakarta XML Binding 3.x works too.

## JAXB ##
JAXB can be used to serialize/deserialize XML with REST Assured. From version 4.5.0 it is not included by default, so if you're using a newer version of Java, such as Java 17, you need to add these two dependencies or use [Jakarta EE](#jakarta-ee):

```xml
<dependency>
    <groupId>javax.xml.bind</groupId>
    <artifactId>jaxb-api</artifactId>
    <version>2.3.1</version>
</dependency>
<dependency>
    <groupId>com.sun.xml.bind</groupId>
    <artifactId>jaxb-impl</artifactId>
    <version>2.3.4</version>
</dependency>
```

## Serialization ##
Let's say we have the following Java object:

```java
public class Message {
    private String message;

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }
}
```

and you want to serialize this object to JSON and send it with the request. There are several ways to do this, e.g:

### Content-Type based Serialization ###

```java
Message message = new Message();
message.setMessage("My messagee");
given().
       contentType("application/json").
       body(message).
when().
      post("/message");
```

In this example REST Assured will serialize the object to JSON since the request content-type is set to "application/json". It will first try to use Jackson if found in classpath and if not Gson will be used. If you change the content-type to "application/xml" REST Assured will serialize to XML using JAXB. If no content-type is defined REST Assured will try to serialize in the following order:

  1. JSON using Jackson 3 (databind)
  1. JSON using Jackson 2 (databind)
  1. JSON using Gson
  1. JSON using Johnzon
  1. JSON-B using Eclipse Yasson
  1. XML using Jakarta EE
  1. XML using JAXB

Since REST Assured 7.0.0, the [json-schema-validator](#json-schema-validation) module brings Jackson 3. So with that module on the classpath, REST Assured uses Jackson 3 for JSON, also when your project uses Jackson 2. That includes `response.jsonPath().getObject(..)`. To use Jackson 2 for all requests:

```java
RestAssured.config = RestAssuredConfig.config().objectMapperConfig(objectMapperConfig().defaultObjectMapperType(ObjectMapperType.JACKSON_2));
```

REST Assured also respects the charset of the content-type. E.g.

```java
Message message = new Message();
message.setMessage("My messagee");
given().
       contentType("application/json; charset=UTF-16").
       body(message).
when().
      post("/message");
```

You can also serialize the `Message` instance as a form parameter:
```java
Message message = new Message();
message.setMessage("My messagee");
given().
       contentType("application/json; charset=UTF-16").
       formParam("param1", message).
when().
      post("/message");
```


The message object will be serialized to JSON using Jackson 3 or Jackson 2 (if present) or Gson (if present) with UTF-16 encoding.

### Create JSON from a HashMap ###

You can also create a JSON document by supplying a Map to REST Assured.
```java
Map<String, Object>  jsonAsMap = new HashMap<>();
jsonAsMap.put("firstName", "John");
jsonAsMap.put("lastName", "Doe");

given().
        contentType(JSON).
        body(jsonAsMap).
when().
        post("/somewhere").
then().
        statusCode(200);
```

This will provide a JSON payload as:

```javascript
{ "firstName" : "John", "lastName" : "Doe" }
```

### Using an Explicit Serializer ###
If you have multiple object mappers in the classpath at the same time or don't care about setting the content-type you can specify a serializer explicity. E.g.

```java
Message message = new Message();
message.setMessage("My messagee");
given().
       body(message, ObjectMapperType.JAXB).
when().
      post("/message");
```

In this example the Message object will be serialized to XML using JAXB.

## Deserialization ##
Again let's say we have the following Java object:

```java
public class Message {
    private String message;

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }
}
```

and we want the response body to be deserialized into a Message object.

### Content-Type based Deserialization ###
Let's assume then that the server returns a JSON body like this:
```javascript
{"message":"My message"}
```

To deserialize this to a Message object we simply to like this:
```java
Message message = get("/message").as(Message.class);
```

For this to work the response content-type must be "application/json" (or something that contains "json"). If the server instead returned

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<message>
      <message>My message</message>
</message>
```

and a content-type of "application/xml" you wouldn't have to change the code at all:
```java
Message message = get("/message").as(Message.class);
```

#### Custom Content-Type Deserialization ####
If the server returns a custom content-type, let's say "application/something", and you still want to use the object mapping in REST Assured there are a couple of different ways to go about. You can either use the [explicit](http://code.google.com/p/rest-assured/wiki/Usage#Using_an_Explicit_Deserializer) approach or register a parser for the custom content-type:

```java
Message message = expect().parser("application/something", Parser.XML).when().get("/message").as(Message.class);
```

or

```java
Message message = expect().defaultParser(Parser.XML).when().get("/message").as(Message.class);
```

You can also register a default or custom parser [statically](#default-values) or using [specifications](#specification-re-use).

### Using an Explicit Deserializer ###
If you have multiple object mappers in the classpath at the same time  or don't care about the response content-type you can specify a deserializer explicitly. E.g.

```java
Message message = get("/message").as(Message.class, ObjectMapperType.GSON);
```

## Configuration ##
You can configure the pre-defined object mappers by using a [ObjectMapperConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/ObjectMapperConfig.html) and pass it to [detailed configuration](#detailed-configuration). For example to change GSON to use lower case with underscores as field naming policy you can do like this:

```java
RestAssured.config = RestAssuredConfig.config().objectMapperConfig(objectMapperConfig().gsonObjectMapperFactory(
                new GsonObjectMapperFactory() {
                    public Gson create(Class cls, String charset) {
                        return new GsonBuilder().setFieldNamingPolicy(LOWER_CASE_WITH_UNDERSCORES).create();
                    }
                }
        ));
```

There are pre-defined object mapper factories for GSON, JAXB, Jakarta EE (JAXB), Jackson 2 and 3, Johnzon and Eclipse Yasson (JSON-B). Since REST Assured 6.3.0 the factory interfaces, such as `GsonObjectMapperFactory` above, are in the package `io.restassured.common.mapper.factory`. The ones in `io.restassured.path.json.mapper.factory` and `io.restassured.path.xml.mapper.factory` still work but are deprecated. The Jackson 1 factory is removed in REST Assured 7.0.0, together with Jackson 1 support.

## Custom ##
By default REST Assured will scan the classpath to find various object mappers. If you want to integrate an object mapper that is not supported by default or if you've rolled your own you can implement the
[io.restassured.mapper.ObjectMapper](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/mapper/ObjectMapper.html) interface. You tell REST Assured to use your object mapper either by passing it as a second parameter to the body:

```java
given().body(myJavaObject, myObjectMapper).when().post("..")
```

or you can define it statically once and for all:
```java
RestAssured.config = RestAssuredConfig.config().objectMapperConfig(new ObjectMapperConfig(myObjectMapper));
```

For an example see [here](https://github.com/rest-assured/rest-assured/blob/master/examples/rest-assured-itest-java/src/test/java/io/restassured/itest/java/CustomObjectMappingITest.java).

# Custom parsers #
REST Assured providers predefined parsers for e.g. HTML, XML and JSON. But you can parse other kinds of content by registering a predefined parser for unsupported content-types by using:
```java
RestAssured.registerParser(<content-type>, <parser>);
```
E.g. to register that mime-type 'application/vnd.uoml+xml' should be parsed using the XML parser do:
```java
RestAssured.registerParser("application/vnd.uoml+xml", Parser.XML);
```
You can also unregister a parser using:
```java
RestAssured.unregisterParser("application/vnd.uoml+xml");
```

Parsers can also be specified per "request":
```java
get(..).then().using().parser("application/vnd.uoml+xml", Parser.XML). ..;
```

and using a [response specification](#specification-re-use).

# Default parser #
Sometimes it's useful to specify a default parser, e.g. if the response doesn't contain a content-type at all:

```java
RestAssured.defaultParser = Parser.JSON;
```

You can also specify a default parser for a single request:
```java
get("/x").then().using().defaultParser(Parser.JSON). ..
```

or using a [response specification](#specification-re-use).

# Default values #
By default REST assured assumes host localhost and port 8080 when doing a request. If you want a different port you can do:
```java
given().port(80). ..
```
or simply:
```java
..when().get("http://myhost.org:80/doSomething");
```
You can also change the default base URI, base path, port and authentication scheme for all subsequent requests:
```java
RestAssured.baseURI = "http://myhost.org";
RestAssured.port = 80;
RestAssured.basePath = "/resource";
RestAssured.authentication = basic("username", "password");
RestAssured.rootPath = "x.y.z";
```
This means that a request like e.g. `get("/hello")` goes to: http://myhost.org:80/resource/hello with basic authentication credentials "username" and "password". See [rootPath](http://code.google.com/p/rest-assured/wiki/Usage#Root_path) for more info about setting the root paths. Other default values you can specify are:

```java
RestAssured.filters(..); // List of default filters
RestAssured.requestSpecification = .. // Default request specification
RestAssured.responseSpecification = .. // Default response specification
RestAssured.urlEncodingEnabled = .. // Specify if Rest Assured should URL encoding the parameters
RestAssured.defaultParser = .. // Specify a default parser for response bodies if no registered parser can handle data of the response content-type
RestAssured.registerParser(..) // Specify a parser for the given content-type
RestAssured.unregisterParser(..) // Unregister a parser for the given content-type
```

You can reset to the standard baseURI (localhost), basePath (empty), standard port (8080), standard root path (""), default authentication scheme (none) and url encoding enabled (true) using:
```java
RestAssured.reset();
```

`reset()` also unbinds the [client](#parallel-tests) that `RestAssured.useClient(..)` bound to the current thread. Since it resets the static settings for every thread, use `RestAssured.resetClient()` to only unbind the client in a parallel suite.

These static defaults are shared by all threads. When tests run in parallel, set them once before the tests start (for example in a `@BeforeAll` method) and don't change them while requests are being made. Put values that differ between tests in the request specification instead, for example `given().baseUri(..).port(..)` or `given(spec)`, or, if tests that run in parallel need different defaults, give each test a client of its own, as [Parallel tests](#parallel-tests) shows. Sending one request specification from many threads at once is safe, since REST Assured 7.0.0 sends a copy of it each time, but don't change one specification from several threads at once. Make sure that filters added with `RestAssured.filters(..)` are thread safe.

# Specification Re-use #
Instead of having to duplicate response expectations and/or request parameters for different tests you can re-use an entire specification. To do this you define a specification using either the [RequestSpecBuilder](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/builder/RequestSpecBuilder.html) or [ResponseSpecBuilder](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/builder/ResponseSpecBuilder.html).

E.g. let's say you want to make sure that the expected status code is 200 and that the size of the JSON array "x.y" has size 2 in several tests you can define a ResponseSpecBuilder like this:

```java
ResponseSpecBuilder builder = new ResponseSpecBuilder();
builder.expectStatusCode(200);
builder.expectBody("x.y.size()", is(2));
ResponseSpecification responseSpec = builder.build();

// Now you can re-use the "responseSpec" in many different tests:
when().
       get("/something").
then().
       spec(responseSpec).
       body("x.y.z", equalTo("something"));
```

In this example the data defined in "responseSpec" is merged with the additional body expectation and all expectations must be fulfilled in order for the test to pass.

You can do the same thing if you need to re-use request data in different tests. E.g.
```java
RequestSpecBuilder builder = new RequestSpecBuilder();
builder.addParam("parameter1", "parameterValue");
builder.addHeader("header1", "headerValue");
RequestSpecification requestSpec = builder.build();
  
given().
        spec(requestSpec).
        param("parameter2", "paramValue").
when().
        get("/something").
then().
        body("x.y.z", equalTo("something"));        
```

Here the request's data is merged with the data in the "requestSpec" so the request will contain two parameters ("parameter1" and "parameter2") and one header ("header1").

Merging only overwrites values that the merged specification sets itself. For example, `given().auth().oauth2("token").spec(requestSpec)` keeps the OAuth 2 token when `requestSpec` has no authentication. To remove the authentication with a specification, set it explicitly with `setAuth(new ExplicitNoAuthScheme())`. Before REST Assured 6.2.0 values such as the base URI, port and authentication were reset by a merge.

A header or cookie that the request already has with the same value isn't added again by a merge, and neither is the same multipart part or filter. So merging two specifications that both set the header `X: 1` sends it once. A header with the same name and another value is still added, and a header that the `HeaderConfig` [overwrites](#header-mergingoverwriting), such as `Content-Type` or `Accept`, replaces the current one. Before REST Assured 7.0.0, equal headers and cookies were added again.

Merging a response specification only changes the expectations that it sets. For example, `expect().statusCode(200).spec(responseSpec)` still checks the status code when `responseSpec` expects none. Before REST Assured 7.0.0, merging cleared the status code, status line, content type, response time, root path, default parser and log detail that the merged specification didn't set. Body expectations defined without a root path take the root path in effect where they're merged, so with `then().rootPath("x").spec(responseSpec)`, the expectation `body("y.size()", ..)` of `responseSpec` checks `x.y.size()`.

## Specifications and the static settings ##

`RequestSpecBuilder` and `ResponseSpecBuilder` don't copy the static settings, such as `RestAssured.baseURI`, `port`, `config`, `filters(..)`, `requestSpecification`, `rootPath` or the registered parsers. A built specification holds only what you set on the builder. The static settings, or those of a [RestAssuredClient](#restassuredclient), are added when the specification is used, with `given(requestSpec)`, `given().spec(..)`, `expect().spec(..)` or `then().spec(..)`, as they are at that time, and what you set on the builder is applied on top. So the headers and cookies of `RestAssured.requestSpecification` are sent once with `given(requestSpec)`, and a change of `RestAssured.config` after the specification was built reaches the request. `SpecificationQuerier.query(requestSpec)` shows only what was set on the builder, for example the base URI `http://localhost` and no static headers or filters. Before REST Assured 7.0.0, the builders copied the static settings when they were created.

To keep a static setting in a specification, set it on the builder:

```java
RequestSpecification requestSpec = new RequestSpecBuilder().setConfig(RestAssured.config()).addParam("parameter1", "parameterValue").build();
ResponseSpecification responseSpec = new ResponseSpecBuilder().rootPath(RestAssured.rootPath).expectStatusCode(200).build();
```

Each config type that you configured in the config of a specification wins over that of `RestAssured.config`, or of the client, where the specification is used.

Some builder methods compute something right away, with the config of the builder: `setBody(..)` serializes the body (ObjectMapperConfig and EncoderConfig), `setSessionId(..)` takes the name of the session id cookie (SessionConfig), `addParam(..)`, `addQueryParam(..)` and `addFormParam(..)` take the update strategy (ParamConfig), `addMultiPart(..)` takes the default control name and file name (MultiPartConfig), and `addHeader(..)` takes which headers overwrite each other (HeaderConfig). The config of the builder is the default one unless you call `setConfig(..)`, and these aren't redone when the specification is used. If you changed one of these settings in `RestAssured.config`, call `setConfig(RestAssured.config())` before those methods:

```java
RestAssured.config = RestAssured.config().sessionConfig(sessionConfig().sessionIdName("phpsessionid"));

RequestSpecification requestSpec = new RequestSpecBuilder().setConfig(RestAssured.config()).setSessionId("1234").build(); // phpsessionid=1234
RequestSpecification other = new RequestSpecBuilder().setSessionId("1234").build(); // JSESSIONID=1234
```

`log(..)` on a builder is different: its logging filter takes its settings from the config of the request when it logs, see [Blacklist Headers from Logging](#blacklist-headers-from-logging).

A specification created by `RequestSpecBuilder.build()` or `ResponseSpecBuilder.build()` can't send a request by itself. Use `given(requestSpec)`, `given().spec(requestSpec)` or `given(requestSpec, responseSpec)` instead.

`given(requestSpec, responseSpec)` is the same as `given().spec(requestSpec).expect().spec(responseSpec)`: it merges both specifications into the static settings, or those of the client bound with `RestAssured.useClient(..)`, as they are when `given(..)` is called. So `RestAssured.responseSpecification` applies too. Before REST Assured 7.0.0, `given(requestSpec, responseSpec)` sent the specifications as they were built and ignored `RestAssured.responseSpecification`.

## Querying RequestSpecification ##
Sometimes it's useful to be able to query/extract values form a RequestSpecification. For this reason you can use the `io.restassured.specification.SpecificationQuerier`. For example:
 
```java
RequestSpecification spec = ...
QueryableRequestSpecification queryable = SpecificationQuerier.query(spec);
String headerValue = queryable.getHeaders().getValue("header");
String param = queryable.getFormParams().get("someparam");
```

# Parallel tests #

The static settings of `RestAssured`, such as `RestAssured.baseURI`, `port`, `config` and `filters(..)`, are shared by all threads. That's fine when the tests that run in parallel use the same settings: set them once, for example in a `@BeforeAll` method, and write your tests with `given()` as usual. You don't need anything else.

It's different when tests that run in parallel need different settings, for example Spring Boot test classes that each start a server on a random port. If each test sets `RestAssured.port`, the threads overwrite each other's value, and a test may send its requests to the server of another test. Since REST Assured 7.0.0, such a test can bind a [RestAssuredClient](#restassuredclient) with its own settings to the thread it runs on, with `RestAssured.useClient(..)`. The test bodies stay the same:

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class OrderTest {

    @LocalServerPort
    int port;

    @BeforeEach
    void useOwnPort() {
        RestAssured.useClient(RestAssuredClient.builder().port(port).build());
    }

    @AfterEach
    void unbindClient() {
        RestAssured.resetClient();
    }

    @Test
    void shows_open_orders() {
        given().
                queryParam("status", "open").
        when().
                get("/orders").
        then().
                statusCode(200);
    }
}
```

While a client is bound, `given()`, `with()`, `when()`, `expect()`, `given(requestSpec)`, `given(requestSpec, responseSpec)` and the static methods that send a request, such as `get("/orders")`, use the settings of the client instead of the static settings, on that thread. `RestAssured.resetClient()` unbinds the client. Unbind it after each test, since the thread may run other tests later. `RestAssured.reset()` also unbinds the client, but it resets the static settings for every thread, so in a parallel suite use `resetClient()`. The static fields and `RestAssured.config()` always give the static settings, whether a client is bound or not.

To use a client for one request, name it with `given(client)`. This is useful when a test talks to a second service:

```java
RestAssuredClient payments = RestAssuredClient.builder().baseUri("http://localhost").port(8081).build();

given(payments).queryParam("orderId", 42).when().get("/payments").then().statusCode(200);
```

A request uses the first of these that applies:

1. The client named in `given(client)`.
1. The client bound to the current thread with `RestAssured.useClient(client)`.
1. The static settings of `RestAssured`.

## Requests on other threads ##

`RestAssured.useClient(..)` binds the client to the current thread only. Other threads don't inherit it, not even threads that the test starts itself, so their requests use the static settings. The binding isn't inherited on purpose: JUnit runs parallel tests on a pool of threads, and an inherited client could end up in another test.

This matters with [Awaitility](https://github.com/awaitility/awaitility), which by default evaluates a condition on a thread of its own:

```java
private RestAssuredClient orders;

@BeforeEach
void useOwnPort() {
    orders = RestAssuredClient.builder().port(port).build();
    RestAssured.useClient(orders);
}

@Test
void order_is_shipped_eventually() {
    // Wrong: the condition runs on Awaitility's thread, so it uses the static settings and not the bound client
    await().until(() -> get("/orders/42/shipment").statusCode() == 200);
}
```

Name the client in the condition:

```java
await().until(() -> given(orders).get("/orders/42/shipment").statusCode() == 200);
```

or let Awaitility poll on the thread of the test:

```java
await().pollInSameThread().until(() -> get("/orders/42/shipment").statusCode() == 200);
```

The same goes for requests in a `CompletableFuture`, an `ExecutorService` or a thread that you start: name the client with `given(client)` there.

## JUnit 5 ##

JUnit 5 runs tests in parallel when you enable it, for example in `src/test/resources/junit-platform.properties`:

```properties
junit.jupiter.execution.parallel.enabled = true
junit.jupiter.execution.parallel.mode.default = concurrent
```

JUnit runs the `@BeforeEach` methods, the test and the `@AfterEach` methods of a test on the same thread. So bind the client in `@BeforeEach`, and not in `@BeforeAll`, which may run on another thread than the tests of the class. A test that runs with `@Timeout(threadMode = Timeout.ThreadMode.SEPARATE_THREAD)`, or code in `assertTimeoutPreemptively(..)`, runs on another thread too, so name the client with `given(client)` there.

## Kotlin and Scala ##

With the [Kotlin extension module](Kotlin#kotlin-extension-module), `Given(client) { }` names the client:

```kotlin
Given(orders) {
    queryParam("status", "open")
} When {
    get("/orders")
} Then {
    statusCode(200)
}
```

With the [Scala extension module](Scala#scala-extension-module), it's `Given(client)(..)`:

```scala
Given(orders)(_.queryParam("status", "open"))
  .When(_.get("/orders"))
  .Then(_.statusCode(200))
```

`RestAssured.useClient(..)` works the same way from Kotlin and Scala: `Given { }` and `Given(..)` without a client then use the bound client.

# RestAssuredClient #

A `RestAssuredClient` is a set of settings, the same ones as the static settings of `RestAssured`: the base URI, port, base path, authentication, config, filters, request and response specification, root path, parsers and so on. It doesn't read the static settings, and it can't be changed once it's built. It has no methods to send a request: requests still start with `given()`, and the client is picked with `given(client)` or `RestAssured.useClient(client)`, as [Parallel tests](#parallel-tests) shows.

## Creating a client ##

`RestAssuredClient.builder()` starts from the values that `RestAssured.reset()` sets. Its methods are named like the static fields and setters of `RestAssured`, without `set`:

```java
RestAssuredClient orders = RestAssuredClient.builder().
        baseUri("http://localhost").
        port(8081).
        basePath("/api").
        authentication(basic("user", "secret")).
        filters(new RequestLoggingFilter()).
        build();
```

The other methods are `urlEncodingEnabled(..)`, `config(..)`, `rootPath(..)`, `requestSpecification(..)`, `responseSpecification(..)`, `defaultParser(..)`, `registerParser(..)`, `unregisterParser(..)`, `sessionId(..)`, `proxy(..)`, `replaceFiltersWith(..)`, `relaxedHTTPSValidation()`, `enableLoggingOfRequestAndResponseIfValidationFails()`, `keyStore(..)` and `trustStore(..)`. As with the static settings, the last value set wins: for example, `relaxedHTTPSValidation()` followed by `config(..)` leaves the SSL config of that config. The builder takes a copy of the request and response specification that you give it, so changing them later doesn't change the client.

`RestAssured.client()` creates a client from the current static settings, the values that `given()` starts from when no client is bound. Later changes to the static settings don't reach it.

A client can't be changed, but `toBuilder()` gives a builder with its values, which builds a new client:

```java
RestAssuredClient admin = orders.toBuilder().authentication(basic("admin", "secret")).build();
RestAssuredClient otherPort = RestAssured.client().toBuilder().port(8082).build();
```

`config()` and `filters()` return the config and the filters of a client.

One client can be used from many threads at once, for example from a `static final` field. Its filters are used by all its requests, so they must be thread safe. `given(client)` returns a new specification each time. Don't change one specification from several threads at once.

## Connections and cookies ##

A client owns no HTTP clients, connections or cookies, so there's nothing to close, and it has no `close()` method. Its requests get their HTTP client the way requests with the static settings do, by the rules of their config (see [HTTP Client Config](#http-client-config)):

* The JDK client, the default, is shared by the requests with the same settings, which reuse its connections.
* Apache HttpClient 5 gets a new client for each request, unless the config has `httpClientConfig().reuseHttpClientInstance()`. Then the requests with that config, or a copy of it, share one pooled client and, with `keepResponseCookies(true)`, its kept cookies.

So two clients with the same config share its pooled client and kept cookies. That includes a client from `RestAssured.client()`, which has the static config, and so shares them with the requests that use the static settings. To give a client cookies of its own, give it a config of its own:

```java
RestAssuredClient client = RestAssuredClient.builder().
        config(RestAssuredConfig.config().httpClient(httpClientConfig().reuseHttpClientInstance().keepResponseCookies(true))).
        build();
```

## Clients and specifications ##

A specification built with `RequestSpecBuilder` or `ResponseSpecBuilder` contains no static settings (see [Specifications and the static settings](#specifications-and-the-static-settings)), so it gets the settings of the client it's used with, and what you set on the builder is applied on top:

```java
RequestSpecification json = new RequestSpecBuilder().setContentType(ContentType.JSON).build();

given(orders).spec(json).body(order).when().post("/orders"); // the base URI, port and base path of orders
given().spec(json).body(order).when().post("/orders");       // the bound client, or the static settings
```

`given(requestSpec, responseSpec)` merges the specifications into the bound client, or the static settings. To use it with a named client, write `given(client).spec(requestSpec).expect().spec(responseSpec)`.

The responses of a client are validated with the root path and the response specification of the client.

## Form authentication and CSRF with a client ##

[Form authentication](#form-authentication) and [CSRF](#csrf) send extra requests, such as the request for the login page or for the page with the CSRF token. These requests start from the settings of the client of the request, without its authentication, as they start from the static settings when no client is used. They also use the config and the proxy of the request, and go to its base URI, port and base path.

# Filters #
A filter allows you to inspect and alter a request before it's actually committed and also inspect and [alter](#response-builder) the response before it's returned to the expectations. You can regard it as an "around advice" in AOP terms. Filters can be used to implement custom authentication schemes, session management, logging etc. To create a filter you need to implement the [io.restassured.filter.Filter](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/filter/Filter.html) interface. To use a filter you can do:

```java
given().filter(new MyFilter()). ..
```

There are a couple of filters provided by REST Assured that are ready to use:
  1. `io.restassured.filter.log.RequestLoggingFilter`: A filter that'll print the request specification details.
  1. `io.restassured.filter.log.ResponseLoggingFilter`: A filter that'll print the response details if the response matches a given status code.
  1. `io.restassured.filter.log.ErrorLoggingFilter`: A filter that'll print the response body if an error occurred (status code is between 400 and 500).

A logging filter created without a pretty-print argument, such as `new ResponseLoggingFilter()` or `new RequestLoggingFilter(LogDetail.BODY, stream)`, pretty prints the body if the log config of the request has pretty printing enabled (`logConfig().enablePrettyPrinting(..)`, enabled by default) when it logs. That's the log config of `given().config(..)`, of the [client](#restassuredclient) of the request, or `RestAssured.config`. Before REST Assured 7.0.0, `ResponseLoggingFilter` and `ErrorLoggingFilter` took the setting of `RestAssured.config` when they were created, and `RequestLoggingFilter` always pretty printed.

### Ordered Filters

As of REST Assured 3.0.2 you can implement the [io.restassured.filter.OrderedFilter](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/filter/OrderedFilter.html) interface if you need to control the filter ordering. Here you implement the `getOrder` method to return an integer representing the precedence of the filter. A lower value gives higher precedence. The highest precedence you can define is `Integer.MIN_VALUE` and the lowest precedence is `Integer.MAX_VALUE`. Filters not implementing [io.restassured.filter.OrderedFilter](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/filter/OrderedFilter.html) will have a default precedence of `1000`. Click [here](https://github.com/rest-assured/rest-assured/blob/master/examples/rest-assured-itest-java/src/test/java/io/restassured/itest/java/OrderedFilterITest.java) for some examples.

### Response Builder ###

If you need to change the [Response](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/response/Response.html) from a filter you can use the [ResponseBuilder](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/builder/ResponseBuilder.html) to create a new Response based on the original response. For example if you want to change the body of the original response to something else you can do:
```java
Response newResponse = new ResponseBuilder().clone(originalResponse).setBody("Something").build();
```

# Logging #
In many cases it can be useful to print the response and/or request details in order to help you create the correct expectations and send the correct requests. To do help you do this you can use one of the predefined [filters](#filters) supplied with REST Assured or you can use one of the shortcuts.

## Request Logging ##
Since version 1.5 REST Assured supports logging the _[request specification](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/specification/RequestSpecification.html)_ before it's sent to the server using the [RequestLoggingFilter](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/filter/log/RequestLoggingFilter.html). Note that the HTTP Builder and HTTP Client may add additional headers then what's printed in the log. The filter will _only_ log details specified in the request specification. I.e. you can NOT regard the details logged by the [RequestLoggingFilter](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/filter/log/RequestLoggingFilter.html) to be what's actually sent to the server. Also subsequent filters may alter the request _after_ the logging has taken place. If you need to log what's _actually_ sent on the wire refer to the [HTTP Client logging docs](http://hc.apache.org/httpcomponents-client-ga/logging.html) or use an external tool such [Wireshark](http://www.wireshark.org/). Examples:

```java
given().log().all(). .. // Log all request specification details including parameters, headers and body
given().log().params(). .. // Log only the parameters of the request
given().log().body(). .. // Log only the request body
given().log().headers(). .. // Log only the request headers
given().log().cookies(). .. // Log only the request cookies
given().log().method(). .. // Log only the request method
given().log().path(). .. // Log only the request path
```

## Response Logging ##
If you want to print the response body regardless of the status code you can do:

```java
get("/x").then().log().body() ..
```

This will print the response body regardless if an error occurred. If you're only interested in printing the response body if an error occur then you can use:

```java
get("/x").then().log().ifError(). .. 
```

You can also log all details in the response including status line, headers and cookies:

```java
get("/x").then().log().all(). .. 
```

as well as only status line, headers or cookies:
```java
get("/x").then().log().statusLine(). .. // Only log the status line
get("/x").then().log().headers(). .. // Only log the response headers
get("/x").then().log().cookies(). .. // Only log the response cookies
```

You can also configure to log the response only if the status code matches some value:
```java
get("/x").then().log().ifStatusCodeIsEqualTo(302). .. // Only log if the status code is equal to 302
get("/x").then().log().ifStatusCodeMatches(matcher). .. // Only log if the status code matches the supplied Hamcrest matcher
```

## Log if validation fails ##

Since REST Assured 2.3.1 you can log the request or response only if the validation fails. To log the request do:
```java
given().log().ifValidationFails(). ..
```

To log the response do:
```java
.. .then().log().ifValidationFails(). ..
```

It's also possible to enable this for both the request and the response at the same time using the [LogConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/LogConfig.html):

```java
given().config(RestAssured.config().logConfig(logConfig().enableLoggingOfRequestAndResponseIfValidationFails(HEADERS))). ..
```

This will log only the headers if validation fails.

There's also a shortcut for enabling logging of the request and response for all requests if validation fails:

```java
RestAssured.enableLoggingOfRequestAndResponseIfValidationFails();
```

As of version 4.5.0 you can also use the `onFailMessage` to specify a message that'll been shown when a test fails. For example:

```java
when().
      get().
then().
      onFailMessage("Some specific message").
      statusCode(200);
```

Now "Some specific message" will be shown in the error message. This is good if you want to e.g. distinguish more easily between tests if they fail.

## Blacklist Headers from Logging ##

As of REST Assured 4.2.0 it's possible to blacklist headers so that they are not shown in the request or response log. Instead the header value will be replaced with `[ BLACKLISTED ]`. You can enable this per header basis using the [LogConfig](https://www.javadoc.io/doc/io.rest-assured/rest-assured/latest/io/restassured/config/LogConfig.html):

```java
given().config(config().logConfig(logConfig().blacklistHeader("Accept"))). ..
```

The response log will the print:

    Request method:   GET
    Request URI:    http://localhost:8080/something
    Proxy:          <none>
    Request params: <none>
    Query params:   <none>
    Form params:    <none>
    Path params:    <none>
    Headers:        Accept=[ BLACKLISTED ]
    Cookies:        <none>
    Multiparts:     <none>
    Body:           <none>

The logging filter of `log()`, as in `given().log().headers()`, and of `RequestSpecBuilder.log(..)`, takes the blacklisted headers, the print stream, the URL encoding of the request URI and pretty printing from the config of the request when it logs. So a blacklist in `RestAssured.config`, in the config of a [client](#restassuredclient), or set with `given().config(..)` after `log()`, applies. Pretty printing that you give explicitly, as in `log().body(false)`, still wins. Before REST Assured 7.0.0, `log()` took these settings from the config as it was when `log()` was called.

The response log hides the blacklisted headers too, whichever way you log it: `then().log()`, `expect().log()`, `ResponseSpecBuilder.log(..)`, [logging if validation fails](#log-if-validation-fails), the response logs of form authentication and CSRF, and a `ResponseLoggingFilter` or `ErrorLoggingFilter` that you create without blacklisted headers. They take the blacklist from the config of the request when they log. Before REST Assured 7.0.0, only `then().log()` hid them in the response log. Blacklisted headers that you give to the constructor of a logging filter are matched ignoring case, like those of `blacklistHeader(..)`, so they're hidden also when the HTTP client gives the header names in lower case, as the JDK client does.

To hide `Authorization`, `Proxy-Authorization` and `Cookie`, use `logConfig().blacklistDefaultSensitiveHeaders()`.

# Root path #
To avoid duplicated paths in body expectations you can specify a root path. E.g. instead of writing:
```java
when().
         get("/something").
then().
         body("x.y.firstName", is(..)).
         body("x.y.lastName", is(..)).
         body("x.y.age", is(..)).
         body("x.y.gender", is(..));
```

you can use a root path and do:

```java
when().
        get("/something").
then().
         rootPath("x.y").
         body("firstName", is(..)).
         body("lastName", is(..)).
         body("age", is(..)).
         body("gender", is(..));
```
You can also set a default root path using:
```java
RestAssured.rootPath = "x.y";
```

In more advanced use cases it may also be useful to append additional root arguments to existing root arguments. To do this you can use the `appendRootPath` method, for example:
```java
when().
         get("/jsonStore").
then().
         rootPath("store.%s", withArgs("book")).
         body("category.size()", equalTo(4)).
         appendRootPath("%s.%s", withArgs("author", "size()")).
         body(withNoArgs(), equalTo(4));
```

It's also possible to detach a root. For example:
```java
when().
         get("/jsonStore").
then().
         rootPath("store.category").
         body("size()", equalTo(4)).
         detachRootPath("category").
         body("size()", equalTo(1));
```

Since REST Assured 7.0.0, the short forms `root(..)`, `noRoot()`, `appendRoot(..)` and `detachRoot(..)`, deprecated since REST Assured 4.0.0, are removed, and so is `setRoot(..)` of `JsonPath` and `XmlPath`. Use `rootPath(..)`, `noRootPath()`, `appendRootPath(..)`, `detachRootPath(..)` and `setRootPath(..)`.

# Path arguments #
Path arguments are useful in situations where you have e.g. pre-defined variables that constitutes the path. For example
```java
String someSubPath = "else";
int index = 1;
get("/x").then().body("something.%s[%d]", withArgs(someSubPath, index), equalTo("some value")). ..
```

will expect that the body path "`something.else[0]`" is equal to "some value".

Another usage is if you have complex [root paths](http://code.google.com/p/rest-assured/wiki/Usage#Root_path) and don't wish to duplicate the path for small variations:
```java
when().
       get("/x").
then().
       rootPath("filters.filterConfig[%d].filterConfigGroups.find { it.name == 'GroupName' }.includes").
       body(withArgs(0), hasItem("first")).
       body(withArgs(1), hasItem("second")).
       ..
```

The path arguments follows the standard [formatting syntax](http://download.oracle.com/javase/1,5.0/docs/api/java/util/Formatter.html#syntax) of Java.

Note that the `withArgs` method can be statically imported from the [io.restassured.RestAssured](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/RestAssured.html) class.

Sometimes it's also useful to validate a body without any additional arguments when all arguments have already been specified in the root path. This is where `withNoArgs` come into play. For example:
```java
when().
         get("/jsonStore").
then().
         rootPath("store.%s", withArgs("book")).
         body("category.size()", equalTo(4)).
         appendRootPath("%s.%s", withArgs("author", "size()")).
         body(withNoArgs(), equalTo(4));
```

# Session support #
REST Assured provides a simplified way for managing sessions. You can define a session id value in the DSL:
```java
given().sessionId("1234"). .. 
```

This is actually just a short-cut for:
```java
given().cookie("JSESSIONID", "1234"). .. 
```

You can also specify a default `sessionId` that'll be supplied with all subsequent requests:
```java
RestAssured.sessionId = "1234";
```

The session id is applied by `RestAssured.config()`, not stored in the `RestAssured.config` field. If you pass the static config yourself and want the session id sent, use `given().config(RestAssured.config())` and not `given().config(RestAssured.config)`.

By default the session id name is `JSESSIONID` but you can change it using the [SessionConfig](#session-config):
```java
RestAssured.config = RestAssured.config().sessionConfig(new SessionConfig().sessionIdName("phpsessionid"));
```

You can also specify a sessionId using the `RequestSpecBuilder` and reuse it in many tests:
```java
RequestSpecBuilder spec = new RequestSpecBuilder().setSessionId("value1").build();
   
// Make the first request with session id equal to value1
given().spec(spec). .. 
// Make the second request with session id equal to value1
given().spec(spec). .. 
```

The session id name of `setSessionId(..)` comes from the config of the builder, not from `RestAssured.config`. If you changed it there, call `setConfig(RestAssured.config())` before `setSessionId(..)`, see [Specifications and the static settings](#specifications-and-the-static-settings).

It's also possible to get the session id from the response object:
```java
String sessionId = get("/something").sessionId();
```

## Session Filter ##
As of version 2.0.0 you can use a [session filter](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/filter/session/SessionFilter.html) to automatically capture and apply the session, for example:
```java
SessionFilter sessionFilter = new SessionFilter();

given().
          auth().form("John", "Doe").
          filter(sessionFilter).
when().
          get("/formAuth").
then().
          statusCode(200);


given().
          filter(sessionFilter). // Reuse the same session filter instance to automatically apply the session id from the previous response
when().
          get("/x").
then().
          statusCode(200);
```

To get session id caught by the `SessionFilter` you can do like this:
```java
String sessionId = sessionFilter.getSessionId();
```

# SSL #
In most situations SSL should just work out of the box. There are however some cases where you'll run into trouble. You may for example run into an SSLException if the server is using an invalid certificate. The easiest way to workaround this is to use "relaxed HTTPs validation". For example:
```java
given().relaxedHTTPSValidation().when().get("https://some_server.com"). .. 
```
You can also define this statically for all requests:
```java
RestAssured.useRelaxedHTTPSValidation();
```
or in a [request specification](#specification-re-use).

Since REST Assured 6.1.0, SSL settings also apply when a request starts as plain `http` and the server redirects it to `https`. This includes relaxed HTTPS validation, key and trust stores, and certificate authentication. Before, they only applied if the first request was already `https`. For example, this works even if `http://localhost:9080` redirects to an `https` address with a self-signed certificate:

```java
given().relaxedHTTPSValidation().when().get("http://localhost:9080/app").then().statusCode(200);
```

This will assume an SSLContext protocol of  `SSL`. To change to another protocol use an overloaded versionen of  `relaxedHTTPSValidation`. For example:

```java
given().relaxedHTTPSValidation("TLS").when().get("https://some_server.com"). .. 
```

You can also be more fine-grained and use your own Java key stores. To trust the server certificate, put it in a trust store and use it like this:

```java
given().trustStore("/pathToJksInClassPath", <password>). ..
```

or you can specify it for every request:

```java
RestAssured.trustStore("/pathToJksInClassPath", <password>);
```

If you already loaded a keystore with a password you can use it as a truststore:
```java
RestAssured.trustStore(keystore);
```

If the server asks for a client certificate (mutual TLS), put the client certificate and its private key in a key store and use it like this:

```java
given().keyStore("/pathToJksInClassPath", <password>). ..
```

or for every request:

```java
RestAssured.keyStore("/pathToJksInClassPath", <password>);
```

The key store doesn't affect which server certificates are trusted. That's decided by the trust store if you configure one, and by the JVM's default trust otherwise. The private key must be readable with the key store password. Since REST Assured 6.2.0 the key store is used even when no trust store is configured. Before, it was ignored in that case. Note that a server that only requests a client certificate, and doesn't trust it, may then reject the connection.

A `KeyStore` that you have already loaded can also be used as key store, with `given().keyStore(keyStore)` or `sslConfig().keyStore(keyStore)`. If its private key has a password, set it with `sslConfig().keyStore(keyStore).keyStore(<password>)`.

You can also define a trust store and a key store in a re-usable [specification](#specification-re-use).

To send a client certificate from a key store file that is also the trust store, you can use certificate authentication:

```java
RestAssured.authentication = certificate("/pathToJksInClassPath", <password>);
```

`RestAssured.certificate(certURL, password)` takes the other SSL settings, such as the key store type, relaxed HTTPS validation and the host name verifier, from the `SSLConfig` of the request when the request is sent: that of `given().config(..)` if the request has one, else that of the [client](#restassuredclient) of the request, else that of `RestAssured.config`. Before REST Assured 7.0.0, it took those of `RestAssured.config` when `certificate(..)` was called, so a config set afterwards didn't apply. `given().auth().certificate(certURL, password)`, and the `certificate(..)` methods that take a `CertificateAuthSettings`, work as before.

You can find a working example [here](https://github.com/rest-assured/rest-assured/blob/master/examples/rest-assured-itest-java/src/test/java/io/restassured/itest/java/SSLTest.java).

For more advanced SSL Configuration refer to the [SSL Configuration](#ssl-config) section.

## SSL invalid hostname ##
If the certificate is specifying an invalid hostname you don't need to create and import a keystore. As of version `2.2.0` you can do:
```java
RestAssured.config = RestAssured.config().sslConfig(sslConfig().allowAllHostnames());
```

to allow all hostnames for all requests or:

```java
given().config(RestAssured.config().sslConfig(sslConfig().allowAllHostnames()). .. ;
```
for a single request.

Note that if you use "relaxed HTTPs validation" then `allowAllHostnames` is activated by default.

# URL Encoding #
Usually you don't have to think about URL encoding since Rest Assured provides this automatically out of the box. In some cases though it may be useful to turn URL Encoding off. One reason may be that you already the have some parameters encoded before you supply them to Rest Assured. To prevent double URL encoding you need to tell Rest Assured to disable it's URL encoding. E.g.

```java
String response = given().urlEncodingEnabled(false).get("https://jira.atlassian.com:443/rest/api/2.0.alpha1/search?jql=project%20=%20BAM%20AND%20issuetype%20=%20Bug").asString();
..
```

or

```java
RestAssured.baseURI = "https://jira.atlassian.com";
RestAssured.port = 443;
RestAssured.urlEncodingEnabled = false;
final String query = "project%20=%20BAM%20AND%20issuetype%20=%20Bug";
String response = get("/rest/api/2.0.alpha1/search?jql={q}", query);
..
```

# Proxy Configuration #
Starting from version 2.3.2 REST Assured has better support for proxies. For example if you have a proxy at localhost port 8888 you can do:
```java
given().proxy("localhost", 8888). .. 
```

Actually you don't even have to specify the hostname if the server is running on your local environment:

```java
given().proxy(8888). .. // Will assume localhost
```

To connect to the proxy itself over TLS you need to supply a third parameter (scheme) or use the `io.restassured.specification.ProxySpecification`. For example:

```java
given().proxy(host("localhost").withScheme("https")). ..
```

where `host` is statically imported from `io.restassured.specification.ProxySpecification`. Since REST Assured 7.0.0 this needs Apache HttpClient 5 (`http-client-apache5`, see [HTTP Client Config](#http-client-config)), which uses the SSL settings of the request for the proxy too. The JDK client, the default, can't connect to a proxy over TLS. An `https` URL goes through a proxy with the scheme `http` as well.

Starting from version 2.7.0 you can also specify preemptive basic authentication for proxies. For example:
  
```
given().proxy(auth("username", "password")).when() ..
```

where `auth` is statically imported from [io.restassured.specification.ProxySpecification](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/specification/ProxySpecification.html). You can of course also combine authentication with a different host:

```java
given().proxy(host("http://myhost.org").withAuth("username", "password")). ..
```

## Static Proxy Configuration ##

It's also possible to configure a proxy statically for all requests, for example:
```java
RestAssured.proxy("localhost", 8888);    
```

or:

```java
RestAssured.proxy = host("localhost").withPort(8888);
```

## Request Specification Proxy Configuration ##
You can also create a request specification and specify the proxy there:

```java
RequestSpecification specification = new RequestSpecBuilder().setProxy("localhost").build();
given().spec(specification). ..
```

# Detailed configuration #
Detailed configuration is provided by the [RestAssuredConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/RestAssuredConfig.html) instance with which you can configure the parameters of [HTTP Client](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/HttpClientConfig.html) as well as [Redirect](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/RedirectConfig.html), [Log](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/LogConfig.html), [Encoder](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/EncoderConfig.html), [Decoder](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/DecoderConfig.html), [Session](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/SessionConfig.html), [ObjectMapper](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/ObjectMapperConfig.html), [Connection](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/ConnectionConfig.html), [SSL](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/SSLConfig.html) and [ParamConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/ParamConfig.html) settings. Examples:

For a specific request:
```java
given().config(RestAssured.config().redirect(redirectConfig().followRedirects(false))). ..
```
or using a RequestSpecBuilder:
```java
RequestSpecification spec = new RequestSpecBuilder().setConfig(RestAssured.config().redirect(redirectConfig().followRedirects(false))).build();
```
or for all requests:
```java
RestAssured.config = config().redirect(redirectConfig().followRedirects(true).and().maxRedirects(0));
```
`config()` and `newConfig()` can be statically imported from `io.restassured.config.RestAssuredConfig`.

## Encoder Config ##
With the [EncoderConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/EncoderConfig.html) you can specify the default content encoding charset (if it's not specified in the content-type header) and query parameter charset for all requests. If no content charset is specified then ISO-8859-1 is used and if no query parameter charset is specified then UTF-8 is used. Usage example:
```java
RestAssured.config = RestAssured.config().encoderConfig(encoderConfig().defaultContentCharset("US-ASCII"));
```

You can also specify which encoder charset to use for a specific content-type if no charset is defined explicitly for this content-type by using the `defaultCharsetForContentType` method in the [EncoderConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/EncoderConfig.html). For example:

```java
RestAssured.config = RestAssured.config(config().encoderConfig(encoderConfig().defaultCharsetForContentType("UTF-16", "application/xml")));
```

This will assume UTF-16 encoding for "application/xml" content-types that does explicitly specify a charset. By default "application/json" is specified to use "UTF-8" as default content-type as this is specified by [RFC4627](https://www.ietf.org/rfc/rfc4627.txt). Before REST Assured 6.2.0 `defaultCharsetForContentType` also changed the default content charset for every other content type. Call `defaultContentCharset(..)` too if you relied on that.

### Avoid adding the charset to content-type header automatically ###

By default REST Assured adds the charset header automatically. To disable this completely you can configure the `EncoderConfig` like this:

```java
RestAssured.config = RestAssured.config(config().encoderConfig(encoderConfig().appendDefaultContentCharsetToContentTypeIfUndefined(false));
```

## Decoder Config ##
With the [DecoderConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/DecoderConfig.html) you can set the default response content decoding charset for all responses. This is useful if you expect a different content charset than ISO-8859-1 (which is the default charset) and the response doesn't define the charset in the content-type header. Usage example:
```java
RestAssured.config = RestAssured.config().decoderConfig(decoderConfig().defaultContentCharset("UTF-8"));
```

You can also use the `DecoderConfig` to specify which content decoders to apply. When you do this the `Accept-Encoding` header will be added automatically to the request and the response body will be decoded automatically. By default GZIP and DEFLATE decoders are enabled. To for example to remove GZIP decoding but retain DEFLATE decoding you can do the following:
```java
given().config(RestAssured.config().decoderConfig(decoderConfig().contentDecoders(DEFLATE))). ..
```

You can also specify which decoder charset to use for a specific content-type if no charset is defined explicitly for this content-type by using the "defaultCharsetForContentType" method in the [DecoderConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/DecoderConfig.html). For example:
  
```java
RestAssured.config = config(config().decoderConfig(decoderConfig().defaultCharsetForContentType("UTF-16", "application/xml")));
 ```
This will assume UTF-16 encoding for "application/xml" content-types that does explicitly specify a charset. By default all JSON content-types use UTF-8 when the response doesn't specify a charset, as [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) requires. This covers `application/json`, `text/json`, `application/json` with extra parameters (such as `application/json; version=1`), and since REST Assured 6.1.0 every `+json` type, such as `application/problem+json` or `application/hal+json`. A charset you configure with `defaultCharsetForContentType` takes precedence. Before REST Assured 6.2.0 `defaultCharsetForContentType` also changed the default content charset for every other content type. Call `defaultContentCharset(..)` too if you relied on that.

## Session Config ##
With the session config you can configure the default session id name that's used by REST Assured. The default session id name is `JSESSIONID` and you only need to change it if the name in your application is different and you want to make use of REST Assured's [session support](#session-support). Usage:

```java
RestAssured.config = RestAssured.config().sessionConfig(new SessionConfig().sessionIdName("phpsessionid"));
```

## Redirect DSL ##
Redirect configuration can also be specified using the DSL. E.g.
```java
given().redirects().max(12).and().redirects().follow(true).when(). .. 
```

By default only redirects of GET and HEAD requests are followed. Since REST Assured 6.3.0 you can follow redirects of POST, PUT, DELETE and other requests too:

```java
RestAssured.config = RestAssured.config().redirect(redirectConfig().followRedirectsForAllMethods(true));
```

## Connection Config ##
Lets you configure connection settings for REST Assured. For example if you want to close the connections of the HTTP client after each response, so that each request gets a new client. You may want to do this if a server, or a proxy in between, doesn't cope with connections that are reused. By default connections are _not_ closed after each response, and the JDK HTTP client, the default, reuses them for the requests that follow.

```java
RestAssured.config = RestAssured.config().connectionConfig(connectionConfig().closeIdleConnectionsAfterEachResponse());
```

`closeIdleConnectionsAfterEachResponseAfter(idleTime, timeUnit)` closes, after each response, only the connections that have been idle for longer than the idle time. It works with Apache HttpClient 5 (`http-client-apache5`) and `httpClientConfig().reuseHttpClientInstance()`. The JDK client closes idle connections after a time that it decides itself, so there it has no effect, and REST Assured logs a warning once.

## Json Config ##
[JsonPathConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/path/json/config/JsonPathConfig.html) allows you to configure the Json settings either when used by REST Assured or by [JsonPath](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/path/json/JsonPath.html). It let's you configure how JSON numbers should be treated.
```java
RestAssured.config = RestAssured.config().jsonConfig(jsonConfig().numberReturnType(NumberReturnType.BIG_DECIMAL))
```

Import `NumberReturnType` from `io.restassured.common.config`. `JsonPathConfig.NumberReturnType` is deprecated since REST Assured 6.3.0.

## HTTP Client Config ##
Lets you configure the HTTP client that REST Assured sends the requests with. Since REST Assured 7.0.0 that's the JDK's `java.net.http.HttpClient` by default, from the `http-client-jdk` module that `rest-assured` depends on.

To send the requests with Apache HttpClient 5 instead, which behaves more like Apache HttpClient 4 that REST Assured used before 7.0.0, add `http-client-apache5` to your test dependencies:

Maven:
```xml
<dependency>
      <groupId>io.rest-assured</groupId>
      <artifactId>http-client-apache5</artifactId>
      <version>7.0.0-RC1</version>
      <scope>test</scope>
</dependency>
```

Gradle:
```groovy
testImplementation 'io.rest-assured:http-client-apache5:7.0.0-RC1'
```

REST Assured then uses it. You can still pick the client for all requests, or for one:

```java
RestAssured.config = RestAssured.config().httpClient(httpClientConfig().client(HttpClientType.APACHE5));
given().config(RestAssured.config().httpClient(httpClientConfig().client(HttpClientType.JDK))). ..
```

or with the system property `-Drestassured.http.client=jdk` or `-Drestassured.http.client=apache5`. See [The HTTP client](ReleaseNotes70#the-http-client) in the release notes for how REST Assured picks the client, the versions of Apache HttpClient 5 it supports, and how the two clients differ from each other and from Apache HttpClient 4.

The JDK client is shared by all requests with the same settings, so they reuse its connections. Apache HttpClient 5 gets a new client, and so a new connection, for each request, as HttpClient 4 did. To reuse one client and its connections for the requests instead:
```java
RestAssured.config = RestAssured.config().httpClient(httpClientConfig().reuseHttpClientInstance());
```

To customize the client beyond the settings below, use the builder of its library. For the JDK client that's `java.net.http.HttpClient.Builder`:

```java
RestAssured.config = RestAssured.config().httpClient(httpClientConfig()
        .customizeClient(java.net.http.HttpClient.Builder.class, builder -> builder.executor(executor)));
```

For Apache HttpClient 5 it's `org.apache.hc.client5.http.impl.classic.HttpClientBuilder`:

```java
RestAssured.config = RestAssured.config().httpClient(httpClientConfig()
        .customizeClient(HttpClientBuilder.class, builder -> builder.addRequestInterceptorFirst(
                (request, entity, context) -> request.addHeader("X-Trace-Id", traceId))));
```

A customizer can't turn on retries, redirects, cookies or decompression, since REST Assured does those itself. See [Customizing the client](ReleaseNotes70#customizing-the-client) for what each setting of `HttpClientBuilder` does, for example how to limit the connections.

Since REST Assured 6.3.0 you can set timeouts and other HTTP settings directly:

```java
RestAssured.config = RestAssured.config().httpClient(httpClientConfig()
        .connectTimeout(Duration.ofSeconds(5))
        .readTimeout(Duration.ofSeconds(10))
        .connectionRequestTimeout(Duration.ofSeconds(2)));
```

`keepResponseCookies(true)` sends the cookies a response sets in the requests that follow it, for example when a redirect is followed (by default they're not kept). `cookieDatePatterns(..)` sets the date formats for reading a non-standard `expires` attribute of those cookies, `expectContinue(true)` sends `Expect: 100-continue`, and `multipartMode(..)` sets how multipart requests are encoded.

These replace the HttpClient 4 parameters, such as `setParam(CoreConnectionPNames.CONNECTION_TIMEOUT, 5000)`, which are deprecated and removed in REST Assured 8.0.0. A parameter without a replacement fails the request. See [Preparing for REST Assured 7.0](PreparingFor70#httpclient-4-parameters) for the full list. `httpClientFactory(..)`, which supplied your own HttpClient 4 instance, is removed in REST Assured 7.0.0.

### Writing your own HTTP client ###

If neither the JDK client nor Apache HttpClient 5 fits, for example because you want to send the requests with OkHttp, you can plug in your own client. You implement two interfaces from `io.restassured.common.spi.http` in `rest-assured-common`: a provider that creates clients, and the client itself.

```java
public class MyHttpClientProvider implements HttpClientProvider {
    public String name() { return "my-client"; }               // what users pick it by
    public String displayName() { return "My HTTP client"; }   // shown in messages
    public String artifact() { return "com.example:rest-assured-my-client"; }
    public String libraryDescription() { return "My HTTP client 1.2.3"; }
    public ClientSharing sharing() { return ClientSharing.SHARED; } // or PER_REQUEST
    public Class<?> builderType() { return null; }              // the builder that customizeClient(..) gets, if any

    public HttpClientInstance newClient(ClientSettings settings) {
        return new MyHttpClientInstance(settings);
    }
}

class MyHttpClientInstance implements HttpClientInstance {
    MyHttpClientInstance(ClientSettings settings) {
        // Set up your library with settings.tls(), proxy(), connectTimeout() and so on,
        // and run settings.customizers() on its builder with customizer.applyTo(builder)
    }

    public HttpResponse send(HttpRequest request) throws IOException {
        // Send request.method(), uri(), headers() and body() with your library, then return
        // the status, the headers and the body stream as they arrived
        return new HttpResponse("HTTP/1.1", statusCode, reasonPhrase, headers, contentLength, bodyStream, libraryResponse::close);
    }

    public void close() {
        // Close your library's client
    }
}
```

The one thing to keep in mind is that your client should send exactly the request it gets and nothing more. REST Assured follows redirects, answers authentication challenges, keeps cookies and decodes gzip itself, so your client must not do any of that, and it shouldn't retry. If the request has a body, add its content type as a `Content-Type` header unless the request already has one. When connecting or waiting for the response times out, throw `ConnectionTimeoutException` or `ResponseTimeoutException`. When your library can't do something that's asked of it, such as NTLM, throw `UnsupportedFeatureException` instead of quietly doing something else. The javadoc of `HttpClientInstance` has the full list.

Your jar also needs two files so that REST Assured can find the provider. The first is `META-INF/services/io.restassured.common.spi.http.HttpClientProvider`, with the class name of your provider:

```
com.example.MyHttpClientProvider
```

The second is `META-INF/rest-assured/http-client/com.example.MyHttpClientProvider.properties`:

```
artifact=com.example:rest-assured-my-client
version=1.0.0
http-spi-revision=1
```

`http-spi-revision` is the revision of the interfaces you built against, `HttpClientSpi.REVISION`, which is 1 in REST Assured 7.0.0. REST Assured refuses a client built for another revision, and tells you so, rather than failing halfway through a request.

REST Assured never picks a client like this on its own, so you name it:

```java
RestAssured.config = RestAssured.config().httpClient(httpClientConfig().client("my-client"));
```

`client(MyHttpClientProvider.class)` and `-Drestassured.http.client=my-client` work too. In OSGi, REST Assured finds the provider with `ServiceLoader`, which needs a ServiceLoader Mediator such as Apache Aries SPI Fly. For complete examples, look at [http-client-jdk](https://github.com/rest-assured/rest-assured/tree/master/modules/http-client-jdk) and [http-client-apache5](https://github.com/rest-assured/rest-assured/tree/master/modules/http-client-apache5).

## SSL Config ##
The [SSLConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/SSLConfig.html) allows you to specify more advanced SSL configuration such as truststore, keystore type and host name verifier. For example:
```java
RestAssured.config = RestAssured.config().sslConfig(sslConfig().with().keystoreType(<type>).and().strictHostnames());
```

Since REST Assured 6.3.0 you can also give it a `javax.net.ssl.SSLContext` and a `javax.net.ssl.HostnameVerifier`:

```java
RestAssured.config = RestAssured.config().sslConfig(sslConfig().sslContext(sslContext).hostnameVerifier(hostnameVerifier));
```

Host names are still verified strictly by default when you set an `SSLContext`. `sslSocketFactory(..)` and `x509HostnameVerifier(..)`, which took Apache HttpClient 4 types, are removed in REST Assured 7.0.0.

## Param Config ##
[ParamConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/ParamConfig.html) allows you to configure how different parameter types should be updated on "collision". By default all parameters are merged so if you do:
  
```java
given().queryParam("param1", "value1").queryParam("param1", "value2").when().get("/x"). ...
```
  
REST Assured will send a query string of `param1=value1&param1=value2`. This is not always what you want though so you can configure REST Assured to *replace* values instead:

```java
given().
        config(config().paramConfig(paramConfig().queryParamsUpdateStrategy(REPLACE))).
        queryParam("param1", "value1").
        queryParam("param1", "value2").
when().
        get("/x"). ..
```

REST Assured will now replace `param1` with `value2` (since it's written last) instead of merging them together. You can also configure the update strategy for each type of for all parameter types instead of doing it per individual basis:

```java
given().config(config().paramConfig(paramConfig().replaceAllParameters())). ..
```

This is also supported in the [Spring Mock Mvc Module](Spring#spring-mock-mvc-module) (but the config there is called [MockMvcParamConfig](http://static.javadoc.io/io.restassured/spring-mock-mvc/7.0.0-RC1/io/restassured/module/mockmvc/config/MockMvcParamConfig.html)).

## Failure Config ##

Added in version 3.3.0 the [FailureConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/FailureConfig.html) can be used to get callbacks when REST Assured validation fails. This is useful if you want to do some custom logging or store data available in the request/response specification or in the response itself somewhere. For example let's say that you want to be notified by email when the following test case fails because the status code is not 200:

```java
given().
    param("x", "y")
when().
    get("/hello")
then().
    statusCode(200);
```

You can then implement a [ResponseValidationFailureListener](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/listener/ResponseValidationFailureListener.html) and add it to the [FailureConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/FailureConfig.html):

```java
ResponseValidationFailureListener emailOnFailure = (reqSpec, respSpec, resp) -> emailService.sendEmail("email@gmail.com", "Important test failed! Status code was: " + resp.statusCode());

given().
    config(RestAssured.config().failureConfig(failureConfig().with().failureListeners(emailOnFailure))).
    param("x", "y")
when().
    get("/hello")
then().
    statusCode(200);
```

## CSRF Config ##

Added in version 5.2.0 the [CsrfConfig](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/config/CsrfConfig.html) can be used to configure REST Assured to support CSRF. It provides more fine-grained control that is not available in the normal [DSL](#csrf).

```java
given().
    config(config().csrfConfig(csrfConfig().with().csrfTokenPath("/loginPageWithCsrf").and().loggingEnabled(LogDetail.BODY))).
when().
    post("/loginPageWithCsrf").
then().
    statusCode(200);
```

# More info #
For more information refer to the [javadoc](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/index.html):
  * [RestAssured](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/RestAssured.html)
  * [RestAssuredMockMvc Javadoc](http://static.javadoc.io/io.restassured/spring-mock-mvc/7.0.0-RC1/io/restassured/module/mockmvc/RestAssuredMockMvc.html)
  * [Specification package](http://static.javadoc.io/io.rest-assured/rest-assured/7.0.0-RC1/io/restassured/specification/package-summary.html)

You can also have a look at some code examples:
  * REST Assured [tests](https://github.com/rest-assured/rest-assured/tree/master/examples/rest-assured-itest-java/src/test/java/io/restassured/itest/java)
  * [JsonPathTest](https://github.com/rest-assured/rest-assured/blob/master/json-path-gpath/src/test/java/io/restassured/path/json/JsonPathTest.java)
  * [XmlPathTest](https://github.com/rest-assured/rest-assured/blob/master/xml-path-gpath/src/test/java/io/restassured/path/xml/XmlPathTest.java)

If you need support then join the [mailing list](http://groups.google.com/group/rest-assured).

For professional support please contact [johanhaleby](https://github.com/johanhaleby).

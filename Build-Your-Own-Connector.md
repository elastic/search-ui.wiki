**Learn about the [Headless Core](https://github.com/elastic/search-ui/wiki/Headless-Core) concepts first!**

***

Search UI has three Connectors in beta:

1. **Elastic App Search**: [search-ui-app-search-connector](https://github.com/elastic/search-ui/tree/master/packages/search-ui-app-search-connector)
2. **Elastic Site Search**: [search-ui-site-search-connector](https://github.com/elastic/search-ui/tree/master/packages/search-ui-site-search-connector)
3. **Elasticsearch**: [search-ui-elasticsearch-connector](https://github.com/elastic/search-ui/tree/master/packages/search-ui-elasticsearch-connector)

Create your own Connector if you don't see your service in the list above.

Connectors need to implement a common interface that Search UI understands.

An example of this is the [App Search API Connector](https://github.com/elastic/search-ui/tree/master/packages/search-ui-app-search-connector).

Building a connector requires two key pieces:

1. Request. Converting the current [Request State](https://github.com/elastic/search-ui/wiki/Headless-Core#1-request-state) and [Query Config](https://github.com/elastic/search-ui/blob/master/README.md#query-config) into the search semantics of your particular Search API.
2. Response. Converting the response from your particular Search API into [Response State](https://github.com/elastic/search-ui/wiki/Headless-Core#2-response-state).

#### Configuration

Each Connector will need to be instantiated with its own set of properties. 

The only properties that Connectors need to have in common is an `additionalOptions` parameter.

| option              | type             | required? | source                                                                                                                                                                        |
| ------------------- | ---------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `additionalOptions` | Function(Object) | optional  | A hook that allows you to inject additional, API specific configuration. More information can be found in the [Configuration: API Calls](https://github.com/elastic/search-ui/blob/master/README.md#api-config) section. |

#### Methods

| method   | params                                       | return                           | description                                                                                                                               |
| -------- | -------------------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `click`  | `props` - Object                             |                                  | This method logs a click-through event to your APIs analytics service. This is triggered when a user clicks on a result on a result page. |
|          | - `documentId` - String                      |                                  | The id of the result that a user clicked.                                                                                                 |
|          | - `requestId` - String                       |                                  | A unique id that ties the click to a particular search request.                                                                           |
|          | - `tags` - Array[String]                     |                                  | Tags used for analytics.                                                                                                                  |
| `search` | `state` - [Request State](https://github.com/elastic/search-ui/wiki/Headless-Core#1-request-state)     | [Response State](https://github.com/elastic/search-ui/wiki/Headless-Core#2-response-state) |                                                                                                                                           |
|          | `queryConfig` - [Query Config](https://github.com/elastic/search-ui/blob/master/README.md#query-config) |                                  |                                                                                                                                           |

#### Errors

For error handling, a method must throw any error with a "message" field populated for any unrecoverable error. This includes things like 404s, 500s, etc.
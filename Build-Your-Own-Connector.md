The Connectors section of the Basic Usage guide explains what exactly
a Connector is and lists our out-of-the-box Connectors.

It is also possible to create your own Connector if you don't see your service in the list above.
Connectors just need to implement a common interface that Search UI understands.

An example of this is the [Site Search API Connector](../search-ui-site-search-connector/README.md).

What you're effectively doing here is two things:

1. Converting the current [Request State](#requeststate) and [Query Config](#queryconfig) into the search semantics of your particular Search API.
2. Converting the response from your particular Search API into [Response State](#responsestate).

#### Configuration

Each Connector will need to be instantiated with its own set of properties. The only properties that Connectors
need to have in common is an `additionalOptions` parameter.

| option              | type             | required? | source                                                                                                                                                                        |
| ------------------- | ---------------- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `additionalOptions` | Function(Object) | optional  | A hook that allows you to inject additional, API specific configuration. More information can be found in the [Customizing API calls - additionalOptions](#apicalls) section. |

#### Methods

| method   | params                                       | return                           | description                                                                                                                               |
| -------- | -------------------------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `click`  | `props` - Object                             |                                  | This method logs a click-through event to your APIs analytics service. This is triggered when a user clicks on a result on a result page. |
|          | - `documentId` - String                      |                                  | The id of the result that a user clicked.                                                                                                 |
|          | - `requestId` - String                       |                                  | A unique id that ties the click to a particular search request.                                                                           |
|          | - `tags` - Array[String]                     |                                  | Tags used for analytics.                                                                                                                  |
| `search` | `state` - [Request State](#requeststate)     | [Response State](#responsestate) |                                                                                                                                           |
|          | `queryConfig` - [Query Config](#queryConfig) |                                  |                                                                                                                                           |

#### Errors

For error handling, a method must throw any error with a "message" field populated for any unrecoverable error. This includes things like 404s, 500s, etc.

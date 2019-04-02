+ [Headless Core Concepts](#headless-core-concepts)
+ [Headless Core Application](#headless-core-application)

## Headless Core Concepts

The core is a separate library which can be used for any JavaScript based implementation.

> [The Search UI Core](https://github.com/elastic/search-ui/tree/master/packages/search-ui).

All of the components in this library use the headless core under the hood. 

You can work directly with the core if you need more than the Components offer.

The Headless Core is managed by the `SearchProvider`, which provides a **"Context"**. 

A **"Context"** is comprised of **"State"** and **"Actions"**:

- SearchProvider: The top-level Component which manages the core and exposes the Context to your application.
- Context: A flattened object containing, as keys, all State and Actions.
- State: The current state of your application. Current search terms, filters, etc.
- Actions: Functions that let you update the State: setSearchTerm, applyFilter, and so on.

It looks like this:

```jsx
<SearchProvider config={config}>
  {/*SearchProvider exposes the "Context"*/}
  {context => {
    // Context contains state, like "searchTerm"
    const searchTerm = context.searchTerm;
    // Context also contains actions, like "setSearchTerm"
    const setSearchTerm = context.setSearchTerm;
    return (
      <div className="App">
        {/*An out-of-the-box Component like SearchBox uses State and Actions under the hood*/}
        <SearchBox />
        {/*We could work directly with those State and Actions also */}
        <input value={searchTerm} onChange={setSearchTerm} />
      </div>
    );
  }}
</SearchProvider>
```

If you are familiar with Redux or [formik](https://github.com/jaredpalmer/formik), it's the same State and Actions pattern.

All the default Components work with the Context directly. This means there are plenty of good examples in the source code!

### SearchProvider

The `SearchProvider` is a top-level Component which is essentially a wrapper around the core.

It exposes the [State](#state) and [Actions](#actions) of the core in a [Context](#context).

Params:

| name     | type     | description                                                                                                                                                                                                                                    |
| -------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config   | Object   | See the [Configuration Options](#config) section.                                                                                                                                                                                              |
| children | function | A render prop function that accepts the [Context](#context) as a parameter. <br/><br/>`(context) => return <div />` |

### Context

The "Context" is a flattened object containing, as keys, all [State](#state) and [Actions](#actions).

We refer to it as "Context" because it is implemented with a [React Context](https://reactjs.org/docs/context.html).

ex.

```js
{
  resultsPerPage: 10, // Request State
  setResultsPerPage: () => {}, // Action
  current: 1, // Request State
  setCurrent: () => {}, // Action
  error: '', // Response State
  isLoading: false, // Response State
  totalResults: 1000, // Response State
  ...
}
```

### Actions

| method              | params                                                                                                                                                                                     | return | description                                                                |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------ | -------------------------------------------------------------------------- |
| `addFilter`         | `name` String - field name to filter on<br/>`value` String - field value to filter on                                                                                                      |        | Add a filter in addition to current filters values.                        |
| `setFilter`         | `name` String - field name to filter on<br/>`value` String - field value to filter on                                                                                                      |        | Set a filter value, replacing current filter values.                       |
| `removeFilter`      | `name` String - field name to filter on<br/>`value` String - field value to filter on                                                                                                      |        | Remove a single filter value.                                              |
| `reset`             |                                                                                                                                                                                            |        | Reset state to initial search state.                                       |
| `clearFilters`      |                                                                                                                                                                                            |        | Clear all filters.                                                         |
| `setCurrent`        | Integer                                                                                                                                                                                    |        | Update the current page number. Used for paging.                           |
| `setResultsPerPage` | Integer                                                                                                                                                                                    |        |                                                                            |
| `setSearchTerm`     | `searchTerm` String<br/> `options` Object<br/>`options.refresh` Boolean - Refresh search results on update. Default: `true`.<br/>`debounce` Number - Length to debounce if using `refresh` |        |                                                                            |
| `setSort`           | `sortField` String - field to sort on<br/>`sortDirection` String - "asc" or "desc"                                                                                                         |        |                                                                            |
| `trackClickThrough` | `documentId` String - The document ID associated with the result that was clicked<br/>`tag` - Array[String] Optional tags which can be used to categorize this click event                 |        | Report a clickthrough event, which is when a user clicks on a result link. |

### State

State can be divided up into two types.

1. Request State - Reflects the state of the most recent request.
2. Result State - Result State is updated AFTER a response is received.
3. Application State - The general state.

For this reason, there are often multiple versions of state. For instance, `searchTerm` and `resultSearchTerm`. This can be relevant in the UI, where you might not want the search term on the page to change until AFTER a response is received, so you'd use the `resultSearchTerm` state.

#### 1. Request State

Reflects the state of the most recent request. 

It is updated at the time a request is made. 

Request state can be set by:

- Using actions, set `setSearchTerm`
- The `initialState` option.
- The URL query string, if `trackUrlState` is enabled.

| option           | type                                   | required? | source                                 |
| ---------------- | -------------------------------------- | --------- | -------------------------------------- |
| `current`        | Integer                                | optional  | Current page number                    |
| `filters`        | Array[[Filter](./src/types/Filter.js)] | optional  |                                        |
| `resultsPerPage` | Integer                                | optional  | Number of results to show on each page |
| `searchTerm`     | String                                 | optional  | Search terms to search for             |
| `sortDirection`  | String ["asc" \| "desc"]               | optional  | Direction to sort                      |
| `sortField`      | String                                 | optional  | Name of field to sort on               |

#### 2. Response State

Response State is updated AFTER an API response is received. 

It is not directly update-able. 

It is updated indirectly by invoking an action which results in a new API request.

| field              | type                                   | description                                                                                                                                                                                                                                                               |
| ------------------ | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `facets`           | Object[[Facet](https://github.com/elastic/search-ui/blob/master/packages/react-search-ui/src/types/Facet.js)]  | Will be populated if `facets` configured in [Configuration](https://github.com/elastic/search-ui/blob/master/README.md#configuration)                                                                                                                                                                                                     |
| `requestId`        | String                                 | A unique ID for the current search results                                                                                                                                                                                                                                |
| `results`          | Array[[Result](https://github.com/elastic/search-ui/blob/master/packages/react-search-ui/src/types/Result.js)] | An array of result items                                                                                                                                                                                                                                                  |
| `resultSearchTerm` | String                                 | As opposed the the `searchTerm` state, which is tied to the current search parameter, this is tied to the searchTerm for the current results. There will be a period of time in between when a request is started and finishes where the two pieces of state will differ. |
| `totalResults`     | Integer                                | Total number of results found for the current query                                                                                                                                                                                                                       |

#### 3. Application State

Application state is the general application state.

| field         | type    | description                                                                                                        |
| ------------- | ------- | ------------------------------------------------------------------------------------------------------------------ |
| `error`       | String  | Error message, if an error was thrown                                                                              |
| `isLoading`   | boolean | Whether or not a search is currently being performed                                                               |
| `wasSearched` | boolean | Has any query been performed since this driver was created? Can be useful for displaying initial states in the UI. |

## Headless Core Application

If you wish to work with Search UI outside of a particular Component, you'll work
directly with the core.

There's 3 ways you can do this:

### 1. The Render Prop on SearchProvider

When you configure `SearchProvider`, you need to provide a function as the child of the provider. 

That function is actually a [Render Prop](https://reactjs.org/docs/render-props.html) that exposes the Context for you to work with.

A good use case for that could be to render a "loading" indicator any time the application is fetching data. 

For example:

```jsx
<SearchProvider config={config}>
  {{isLoading} => (
    <div className="App">
      {isLoading && <div>I'm loading now</div>}
      {!isLoading && <Layout
        header={<SearchBox />}
        bodyContent={<Results titleField="title" urlField="nps_link" />}
      />}
    </div>
  )}
</SearchProvider>
```

You could also use it to add a clear filters button:

```jsx
<SearchProvider config={config}>
  {({ isLoading, clearFilters }) => (
    <div className="App">
      {isLoading && <div>I'm loading now</div>}
      {!isLoading && (
        <Layout
          header={
            <div>
              <SearchBox />
              <button onClick={clearFilters}>Clear</button>
            </div>
          }
          bodyContent={<Results titleField="title" urlField="nps_link" />}
        />
      )}
    </div>
  )}
</SearchProvider>
```

### 2. `withSearch`

This is typically used for creating your own Components.

See [Build Your Own Component](https://github.com/elastic/search-ui/wiki/Build-Your-Own-Component).

### 3. With `SearchConsumer`

If you prefer a [Render Props](https://reactjs.org/docs/render-props.html) approach rather than
the [Higher Order Components](https://reactjs.org/docs/higher-order-components.html) approach of `withSearch`, you can use `SearchConsumer`.

```jsx
import { SearchConsumer } from "@elastic/react-search-ui";
```

```jsx
<SearchConsumer>
  {{ isLoading } => (
    <div>isLoading</div>
  )}
</SearchConsumer>
```
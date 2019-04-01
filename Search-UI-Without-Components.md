If you wish to work with Search UI outside of a particular [Component](#components), then you'll need to work
directly with [The Headless Core](#core).

There's 3 ways you can do this:

#### 1. The Render Prop on SearchProvider

When you configure [SearchProvider](#advancedsearchprovider), you need to provide a function as the child of the provider. That function is actually a [Render Prop](https://reactjs.org/docs/render-props.html) that exposes the [Context](#context) for you to work with.

A good use case for that could be to render a "loading" indicator any time the application is fetching data. For example:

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

You could also use it to add a clear filters button, for example:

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

#### 2. `withSearch`

This is typically used for creating your own Components. Read more in the [Creating your own Components](#customcomponents) section.

#### 3. With `SearchConsumer`

If you prefer a [Render Props](https://reactjs.org/docs/render-props.html) approach rather than
the [Higher Order Components](https://reactjs.org/docs/higher-order-components.html) approach of `withSearch`, you can use
`SearchConsumer`.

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

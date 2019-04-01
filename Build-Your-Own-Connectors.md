We provide a variety of out of the box. 

However, there will be cases
where you we don't have a Component you need.

In this case, we provide a [Higher Order Component](https://reactjs.org/docs/higher-order-components.html),
called [withSearch](./src/withSearch.js), which gives you access to work directly with Search UI's [Context](#context).

This lets you create your own Components for Search UI.

Ex. Creating a Component for clearing all filters

```jsx
import React from "react";
import { withSearch } from "@elastic/react-search-ui";

function ClearFilters({ filters, clearFilters }) {
  return (
    <div>
      <button onClick={() => clearFilters()}>
        Clear {filters.length} Filters
      </button>
    </div>
  );
}

export default withSearch(ClearFilters);
```
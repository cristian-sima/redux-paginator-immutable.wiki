It creates a new paginator.

```jsx
type PaginatorSettings = {
  key: string;
  manageEntity: any;
  resultsKey: string;

  // by default "{rowsPerLoad} from x25/utility/others"
  rowsPerLoad?: number;

  // by default "(items) => items"
  manipulateItems?: (items: any) => any;

  // by default "Total"
  totalKey?: string;

   // by default "page"
  pageArgName?: string;

  // default "ID"
  idKey?: string;
}


type EndpointData = {
  path : string;
  cb : () => string;
};


/*
if (typeof Endpoint === "object") {
  return {
    path : Endpoint.path,
    cb   : Endpoint.cb,
  };
}

return {
  path : Endpoint,
};
*/
type Endpoint = EndpointData | string;

type PaginatorReturns = {
  key: string;
  rowsPerLoad: number;
  
  manipulateItems: (items : any) => any;
  pagesReducer: PagesReducer;
  itemsReducer: ItemsReducer;

  requestPage: (page : number, token : string) => Action;
  resetView: (token : string) => Action;
  changeView: ({ view : number; token : string; })  => Action;
  clearData: () => Action;
}

type CreatePaginator = (endpoint: Endpoint, info: PaginatorSettings) => PaginatorReturns;

type OnlyForEndpoint = (endpoint : string, reducer : any) =>
(state? : any, action : { meta: { endpoint : string }}) => any;
```

## Structure 

```jsx
const createPaginator : CreatePaginator = (endpointData : Endpoint, settings : PaginatorSettings) 
```

The function returns an object with this form: 

```jsx
type PaginatorReturns = {
  key: string;
  rowsPerLoad: number;
  
  // utils
  manipulateItems: (items : any) => any;

  // reducers
  pagesReducer: PagesReducer;
  itemsReducer: ItemsReducer;

  // actions
  requestPage: (page : number, token : string) => Action;
  resetView: (token : string) => Action;
  changeView: ({ view : number; token : string; })  => Action;
  clearData: () => Action;
}

```

## Example 

```jsx
import { createPaginator, manageEntity, manipulateItems } from "redux-paginator-immutable";

import { normalizrAccountJournal } from "./request";

export const journalsPaginator = createPaginator("/api/settings/account-journals", {
  key             : "accountJournals",
  resultsKey      : "AccountJournals",
  manageEntity    : manageEntity(normalizrAccountJournal),
  manipulateItems : manipulateItems(),
});
```

```jsx

import { createItemReducer } from "redux-paginator-immutable";

const selectors = createItemReducer(journalsPaginator);

const paginators = [journalsPaginator];

export {
  selectors,
  paginators,
};
```
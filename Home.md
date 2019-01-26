Welcome to the redux-paginator-immutable wiki!

The module exports:
- `<Info ...props />`
- `<LoadingButtton ...props />`
- `createPaginator`
- `paginatorMiddleware`
- `paginatorSelectors`

## `<Info ...props />`

```jsx
type InfoPropTypes = {
  shown: number;
  total: number;
  one: string;
  all: string;
};
```

## `<LoadingButton ...props />`

```jsx
type LoadingButtonPropTypes = {
  isFetching: bool;
  hasProblems: bool;

  onLoadMoreClick: () => void;
};
```
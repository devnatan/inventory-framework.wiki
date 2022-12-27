IF pagination allows you to display a large amount of data in an inventory by separating it into pages.

## Pagination State

First let's take a look at the paging state declaration, this is what you'll use to control and set the paging data source for your view contexts.

```kt
<T> PaginationState<T> paginationState(Supplier<List<T>>! sourceProvider, BiConsumer<ViewItem, T>! itemModifier)
```

Pagination state is [immutable object](https://wikipedia.org/wiki/Immutable_object), you should not update it, instead the data will be applied according to the pagination source provider. 
  * `sourceProvider` parameter will be used to define the pagination data.
  * `itemModifier` will be used to **modify the items that will be displayed** in the inventory for each paginated element.

This is how you will normally declare it.
```java
final PaginationState<String> paginationState = paginationState(ArrayList::new, this::onPaginatedItemRender);

private void onPaginatedItemRender(ViewItem item, String value) {
    item.withItem(...);
}
```
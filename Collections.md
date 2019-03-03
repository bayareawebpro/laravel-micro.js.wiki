### Collections Utility

This class has two use cases: 
1) Simple Array CRUD functionality.
2) Interface Directly with a Paginated Laravel Response.

```
import {Collection} from "laravel-micro.js"
const collection = new Collection(response.data)
```

[Documentation & Example Vue Components on Medium](https://medium.com/@danielalvidrez/laravel-paginated-collections-with-vue-js-d68c0af05554)

`get(field)`
Get an attribute from the collection instance.

`set(field, value)`
Set an attribute on the collection instance.

`setState(obj)`
Set the collection instance state.

`flush()`
Reset the collection instance to it's default state.

`append(obj, dupes = false)`
Append an object to the collection data state.

`prepend(obj, dupes = false)`
Prepend an object to the collection data state.

`has(obj)`
Does the collection data state contain a specific object?

`find(obj ={id: 1}, 'id')`
Find all objects by property.

`first(obj ={id: 1}, 'id')`
Get the first object by property.

`update(obj ={id: 1, canceled: true}, 'id')`
Update an object by property with new partial properties.

`remove(obj ={id: 1}, 'id')`
Remove an object by property.

`replace(obj ={…}, 'id')`
Replace a full object by property.

`toggleSortable(String)`
Toggle the sortBy attribute relating to a specific field.

`isCurrentPage(Number)`
Is the current page equal to the number argument?

`currentPage`
Current page number (computed getter).

`previousPage()`
De-increment the page number.

`nextPage()`
Increment the page number.

`page(Number`)
Set the page number.

`items (value getter)`

`hasItems (computed getter)`

`hasPagination (computed getter)`

`hasNextPage (computed getter)`

`hasPreviousPage (computed getter)`

`shouldRenderLinks (computed getter)`

`sort (value getter / setter)`

`orderBy (value getter / setter)`

`perPage (value getter / setter)`

`perPageOptions (value getter)`

`isOrderedBy(String)`
Is the collection ordered by the argument value?

`isSorted(String)`
Is the collection sorted by the argument value?

`buildLinks(Number (currentPage), Number (lastPage))`
Build the pagination links.

`pagination` (computed getter)
urlParams (computed getter) Primary Watchable Properties



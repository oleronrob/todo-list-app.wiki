## TODO VIEW
View that abstracts away the browser's DOM completely.

It has two simple entry points:
* bind(eventName, handler) Takes a todo application event and registers the handler.
* render(command, parameterObject) Renders the given command with the options.
	     
### View._removeItem(id)
Remove item with id.

### View._clearCompleteButton(completedCount, visible)
Display or not completed button.

### View._setFilter(currentPage)
Active button of the currentPage selection.

### View._elementComplete(id, completed)
Completed button status.

### View._editItem(id, title)
Create input element for todo and get focus.

### View._editItemDone(id, title)
Remove editItem and place title in todo list.

### View._itemId(element)
Return item ID.

### View._bindItemEditDone(handler)
Check item edit done.

### View._bindItemEditCancel(handler)
Check item edit canceled.

### View.bind(event, handler)
Check event and pass it in handler.

### View.render(viewCmd, parameter)
Render functions.
#### showEntries()
#### removeItem()
#### updateElementCount()
#### clearCompletedButton()
#### contentBlockVisibility()
#### toggleAll()
#### setFilter()
#### clearNewTodo()
#### ElementComplete()
#### editItem()
#### editItemDone()


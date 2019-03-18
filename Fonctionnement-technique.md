# Fonctionnement technique
## Arborescence

## Structure
### application
### JSON
### Local storage
### Controller

## CSS

# TODO
## TODO STORAGE
### store(name, callback)
Creates a new client side storage object and will create an empty collection if no collection already exists.

### store.find(query, callback)
Finds items based on a query given as a JS object.

### store.findAll(callback)
Will retrieve all data from the collection.

### store.save(updateData, callback,id)
Will save the given data to the DB. If no item exists it will create a new item, otherwise it'll simply update an existing item's properties.

### store.remove(id, callback)
Will remove an item from the Store based on its ID.

### store.drop(callback)
Will drop all storage and start fresh.


## [Model](https://github.com/oleronrob/todo-list-app/wiki/Model)
## TODO MODEL
Creates a new Model instance and hooks up the storage.

### Model.create(title, callback)
Creates a new todo model. Save it in storage.

### Model.read(query, callback)
Read todos by pass query from the storage.

### Model.update(id, data, callback)
Updates a model by giving it an ID, data to update, and a callback to fire when the update is complete.

### Model.remove(id, callback)
Removes a model from storage.

### Model.removeAll(callback)
WARNING: Will remove ALL data from storage.

### Model.getCount(callback)
Returns a count of all todos.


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



## CONTROLLER
Takes a model and view and acts as the controller between them.
### Controller.setView(locationHash)
Loads and initialises the view.

### Controller.showAll()
An event to fire on load. Will get all items and display them in the todo-list.

### Controller.showActive()
Renders all active tasks.

### Controller.showCompleted()
Renders all completed tasks.

### Controller.addItem(title)
An event to fire whenever you want to add an item. Simply pass in the event object and it'll handle the DOM insertion and saving of the new item.

### Controller.editItem(id)
Triggers the item editing mode.

### Controller.editItemSave(id,title)
Finishes the item editing mode successfully.

### Controller.editItemCancel(id)
Cancels the item editing mode.

### Controller.removeItem(id)
By giving it an ID it'll find the DOM element matching that ID, remove it from the DOM and also remove it from storage.

### Controller.removeCompletedItems()
Will remove all completed items from the DOM and storage.

### Controller.toggleComplete(id, completed, silent)
Give it an ID of a model and a checkbox and it will update the item in storage based on the checkbox's state.

### Controller.toggleAll(completed)
Will toggle ALL checkboxes' on/off state and completeness of models. Just pass in the event object.

### Controller._updateCount()
Updates the pieces of the page which change depending on the remaining number of todos.

### Controller._filter(force)
Re-filters the todo items, based on the active route.
{boolean|undefined} force  forces a re-painting of todo items.

### Controller._updateFilterState(currentPage)
Simply updates the filter nav's selected states.

## TEMPLATE
### Template.show(data)
Set DOM for each datas (id, title, completed, checked)
 
### Template.itemCounter(activeTodos)
Displays a counter of how many to dos are left to complete

### Template.clearCompletedButton(completedTodos)
Updates the text within the "Clear completed" button

## HELPERS
Helpers functions for manipulate the DOM





 


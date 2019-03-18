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
### store.find
### store.findAll
### store.save
### store.remove
### store.drop

## [Model](https://github.com/oleronrob/todo-list-app/wiki/Model)
## TODO MODEL
### Model.create
### Model.read
### Model.update
### Model.remove
### Model.removeAll
### Model.getCount

## TODO VIEW
### View._removeItem(id)
### View._clearCompleteButton(completedCount, visible)
### View._setFilter(currentPage)
### View._elementComplete(id, completed)
### View._editItem(id, title)
### View._editItemDone(id, title)
### View.render(viewCmd, parameter)
#### showEntries()
#### removeItem()
#### updateElementCount()
#### clearCompletedButton
#### contentBlockVisibility()
#### toggleAll()
#### setFilter()
#### clearNewTodo()
#### ElementComplete()
#### editItem()
#### editItemDone()

### View._itemId(element)
### View._bindItemEditDone(handler)
### View._bindItemEditCancel(handler)
### View.bind(event, handler)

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





 


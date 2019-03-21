## Dependencies

[[Images/packagejson.PNG]]
## Arborescence

[[Images/tree.PNG]]
## Structure
MVC (Model-View-Controller) Model

[[Images/mvc model.png]]

With storage (browser is used in this application)

[[Images/MVC-datastorage.png]]

### JSON
Browser storage uses JSON format to save todos.

This is an example : 
[[Images/todo json example.PNG]]

## CSS
CSS used came from two files served by node modules

```
node_modules/todomvc-common/base.css
node_modules/todomvc-app-css/index.css
```

# JS files
## [Store](https://github.com/oleronrob/todo-list-app/wiki/Store)
## [Model](https://github.com/oleronrob/todo-list-app/wiki/Model)
## [View](https://github.com/oleronrob/todo-list-app/wiki/View)
## [Controller](https://github.com/oleronrob/todo-list-app/wiki/Controller)

## TEMPLATE
### Template.show(data)
Set DOM for each datas (id, title, completed, checked)
 
### Template.itemCounter(activeTodos)
Displays a counter of how many to dos are left to complete

### Template.clearCompletedButton(completedTodos)
Updates the text within the "Clear completed" button

## HELPERS
Helpers functions for manipulate the DOM





 


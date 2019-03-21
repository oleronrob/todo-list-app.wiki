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


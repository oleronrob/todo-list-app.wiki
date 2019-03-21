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

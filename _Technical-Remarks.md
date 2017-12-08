Remarks about the project, external libraries etc.

* webApi auth: Cookieauth was necessary to use browser to reach auth pages - elmah.axd for instance and /api/..
* google analytics: Apparently 'ignoring localhost + test filters' only works for future visits?
* source-map: original position name & column props are null
* server-side controller: return Ok(string.Empty); With just Ok(), it return the response with no content-type. Apparetnly Firefox default for no content-type is xml and logs 'no element found' message on console.
* breeze save queuing for concurrent saves http://www.getbreezenow.com/documentation/concurrent-saves
 tried this but should be improved. Before calling saveChanges function, we set each modified entities'
 RowVersion property in prepareSaveBatches function in dataContext.js. And this function is getting
 called before queuing operation, which means it stores outdated (invalid RowVersion) entities
 (normally after save operation it was updating local entity with RowVersion that comes from the server)
 and in the second call it returns 'Conflict' error message.

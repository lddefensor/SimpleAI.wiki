The RouterPath Class is a helper class that transforms delimited string (assuming to be the path that follows after Application's URL) into the following:
* Controller Name
* Method name
* Array of Parameters for Method
* Url Params (_GET) (the name=value pair after ? in  a url)

## Constructor 
- accepts a string.
Parses the string using php's native function _parse_url _ and assigns this as the class's _queryString_ property. The queryString expects two associative keys from this, namely 'path' and 'query'. Path is the string before '?' and query is the list of name=value pairs that follows after '?' and is separated by '&'.

- if _path_ is set on _queryString_, the property _actions_ is assigned as the list of strings separated by '/' in the value of _path_, else this is default to an empty array.




## Namespace and Path
- **namespace**: Ulap\Helpers
- **path**: LIB . DS . 'Helpers' . DS . 'RoutePath.php'

The RouterPath Class is a helper class that transforms delimited string (assuming to be the path that follows after Application's URL) into the following:
* Controller Name
* Method name
* Array of Parameters for Method
* Url Params (_GET) (the name=value pair after ? in  a url)

## Constructor 
- accepts a string.
Parses the string using php's native function **_parse_url_** and assigns this as the class's **_queryString_** property. The queryString expects two associative keys from this, namely **_path_** and **_query_**. **_Path_** is the string before **?** and **_query_** is the list of **_name=value_** pairs that follows after **?** and is separated by **&**.

- if **_path_** is set on **_queryString_**, the property **_actions_** is assigned as the list of strings separated by **/** in the value of **_path_**, else this is default to an empty array.

## getController
- returns the name of the first string in **_queryString_** **_path_** property, or the first value of **_actions_** property. If not set, returns the value defined by constant **_DEFAULT_ACTION_** 

## getMethod
- returns the name of the second string in **_queryString_** **_path_** property, or the second value of **_actions_**. If not set, returns the value defined by constant **_DEFAULT_METHOD_** 

## getParameters
- returns the rest of the string in in **_queryString_** **_path_** property, after _method_, or the rest of the values in the **_actions_** array. Defaults to an empty array. 



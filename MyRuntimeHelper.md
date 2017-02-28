## Namespace and Path
- **namespace**: Ulap\Helpers
- **path**: LIB . DS . 'Helpers' . DS . 'MyRuntimeHelper.php'
The MyRuntimeHelper Class is a helper class that allows instantiation of classes given a Path and ClassName given that the class is within **_App_** namespace. 
## Constructor
- accepts two string parameters, **_path_** and **_className_**. 
- If file given by **_path_** does not exist, a MyRuntimeException with code 1002 will be thrown.
- If the class given by **_className_** does not exists even on inclusion of file, that contains the supposed class, a MyRuntimeException with code 1001 will be thrown.
- If no exception is thrown, the **_className_** is assigned to the class's **_className_** property.

## instantiateClass
- **_parameters_**: array $args (defaults to null)
- instantiates the class given by **_className_** and assigns it to **_instance_** property of class

### Exceptions thrown
- if class is not instantiable - MyRuntimeException ErrorCode: 1004
- if arguments passed is insufficient - MyRuntimeException ErrorCode: 1003

## hasMethod
- **_parameters_**: string method
- checks if the given **_instance_** contains a method with the name given in **_method_**, returns true or false

## invokeMethod
- **_parameters_**: string $method
- **_parameters_**: array $args (defaults to null)

- invokes the **_instance_**'s **_method_**

### Exceptions thrown
- if the number of **_args_** is less than required number of arguments - MyRuntimeException, ErrorCode: 1008
- if method does not exists - MyRuntimeException, ErrorCode: 1007




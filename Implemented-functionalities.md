# Implemented functionalities

## Configuration functionalities
### Create configuration 
Create a new configuration node with a name.

> @param name name of the configuration

```python
CALL tagging.createConfiguration( String name );
```

## Use Case functionalities
### Add a use case 
Create a new use case and attach it to a parent node. The parent node can be a configuration node or another use case node. An exception will be thrown if the parent node isn't of these two types.

> @param `Long` IdParent Id of the parent node
> @param `String` Name Name of the use case 
> @param `Boolean` Active State of the Use Case 

```python
CALL tagging.useCases.add( Long IdParent, String Name, Boolean Active );
```
### List Use Case
List all use case in the database, and return an array containing their name, active status and ID. 

```python 
CALL tagging.useCases.list()
```
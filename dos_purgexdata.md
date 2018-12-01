Removes all extended entity data (xdata) that is attached to an entity regardless of the `APPNAME`.
### Syntax
```
(dos_purgexdata entity)
```
### Parameters
`entity`

The name of the entity to modify.
### Returns
**T** if successful.

**nil** on error.
### Example
```
Command: (dos_purgexdata (car (entsel "\nSelect object:")))
T
```
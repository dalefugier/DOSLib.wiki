Determines whether the current user has power user rights. This is done by confirming membership in the local power users group.

### Syntax
```
(dos_ispoweruser)
```
### Returns

**T** if the current user is member of the local power users group.

**nil** if not a member of the local power users group, or on error.

### Example
```
Command: (dos_ispoweruser)
T
```

Sets a string value, or REG_SZ, to a key in the Windows Registry.

**WARNING**: Using registry functions incorrectly can cause serious problems that may require you to reinstall your operating system. Use the registry functions carefully.

### Syntax
```
(dos_regsetstr hive key name str-value)
```
### Parameters

`hive`

The registry hive. Valid values include:

| Hive |
|:---|
| HKEY_CURRENT_USER |
| HKEY_LOCAL_MACHINE |
| HKEY_USERS |
| HKEY_CURRENT_CONFIG |
| HKEY_CLASSES_ROOT |
| HKEY_PERFORMANCE_DATA |
| HKEY_DYN_DATA |

`key`

The registry key.

`name`

The name of the value to modify.

`str-value`

The value to set

### Returns

T if successful.

**nil** on error.

### Examples
```
Command: (dos_regsetstr "HKEY_CURRENT_USER" "Software\\MyCompany\\MyProduct" "Name" "Value")
"Value"
```

Sets an integer value, or REG_DWORD, to a key in the Windows Registry.

**WARNING**: Using registry functions incorrectly can cause serious problems that may require you to reinstall your operating system. Use the registry functions carefully.

### Syntax
```
(dos_regsetint hive key name int-value)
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

`int-value`

The value to set

### Returns

T if successful.

**nil** on error.

### Examples
```
Command: (dos_regsetint "HKEY_CURRENT_USER" "Software\\MyCompany\\MyProduct" "Number" 4)
4
```

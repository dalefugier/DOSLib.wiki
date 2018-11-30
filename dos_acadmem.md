Returns AutoCAD memory statistics.
### Syntax
```
(dos_acadmem)
```
### Parameters
`n/a`
### Returns
A list containing AutoCAD memory statistics if successful. The list elements are as follows:

`WorkingSetSize`

Current working set size, in bytes.
 
`PeakWorkingSetSize`

Peak working set size, in bytes.
 
`PageFaultCount`

Number of page faults.
 
`PagefileUsage`

Current space allocated for the pagefile, in bytes. Those pages may or may not be in memory.
 
`PeakPagefileUsage`

Peak space allocated for the pagefile, in bytes.
 
`QuotaPagedPoolUsage`

Current paged pool usage, in bytes.
 
`QuotaPeakPagedPoolUsage`

Peak paged pool usage, in bytes.
 
`QuotaNonPagedPoolUsage`

Current nonpaged pool usage, in bytes.
 
`QuotaPeakNonPagedPoolUsage`

Peak nonpaged pool usage, in bytes.

**nil** on error.
### Example
```
Command: (dos_acadmem)
(16003072 73891840 43562 57044992 58130432 469140 481864 46140 49708)
```
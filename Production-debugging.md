# Production debugging
## Memory leaks
### WinDbg
1. Download https://go.microsoft.com/fwlink/p/?LinkID=822845
2. Leave only **Debugging Tools for Windows**
3. File -> Symbol file path -> srv\*C:\symbols*http://msdl.microsoft.com/download/symbols
4. Drag a \*.dmp file in WinDbg
5. Type **.loadby sos clr** -> **!threads** to check if sos.dll was successfully loaded
6. Use **!dumpheap -stat** and **!dumpheap -stat -type \[CLR_Type_Name\]** to see memory leaks

### Perfmon
1. Elevated cmd **cd C:\Windows\Microsoft.NET\Framework\v4.0.30319** -> **lodctr netmemorycache.ini**
2. Add performance counters in **perfmon.exe** : 
 * **Process\Private Bytes** (for the w3wp process)
 * **.NET Memory Cache 4.0\Cache Entries** (for the app pool)
3. Switch to report view -> take note private bytes

## System crash
### DebugDiag
1. Download https://www.microsoft.com/en-us/download/details.aspx?id=49924
2. Open **DebugDiag** and **Create rule**
 1. **Crash rule** -> IIS Web App Pool -> choose app pool
 2. **Exceptions** -> Add -> CLR 4 Exception -> System.Exception
 3. **Action type** -> Mini Dump
 4. **Save, close and confirm rule** -> note folder where *.dmp files are stored
3. Open the first \*.dmp in **VS** -> **Debug with Managed only** -> **Break**
4. Open the second \*.dmp in **VS** -> note **Heap Information** in **Dump Summary**

## High CPU
### WinDbg
1. **!runaway** to sort threads by how busy they are
2. **~[ThreadNumber]s** to switch to a thread
3. **!clrstack** to see the stack

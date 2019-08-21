## Memory Model Diagram for a Multi core system
<table>
<tr><td>Core1</td><td>Core2</td><td>Core3</td><td>Core4</td></tr>
<tr><td>register1</td><td>register2</td><td>register3</td><td>register4</td></tr>
<tr><td>L1 Cache</td><td>L1 Cache</td><td>L1 Cache</td><td>L1 Cache</td></tr>
<tr><td colspan=2 align="center">L2 Cache</td><td colspan=2 align="center">L2 Cache</td></tr>
<tr><td colspan=4 align="center">L3 Cache</td></tr>
<tr><td colspan=4 align="center">RAM</td></tr>
</table>

## Important concepts of the Java memory model

1. Order of execution: No matter in which way compiler executes the statements in a program the result should always be the same  
2. Happens before relationship
# SS7FW Performance tests
To measure SS7FW performance the following commands can be used.

Test 1 SS7FW instance on localhost:
```
mvn exec:java -Dexec.mainClass="ss7fw.SS7Firewall" &
mvn exec:java -Dexec.mainClass="ss7fw.SS7FirewallPerformanceTests"
```

Test 2 SS7FW intances to measure encryption and signature performance on localhost:
```
mvn exec:java -Dexec.mainClass="ss7fw.SS7FirewallSecondInstance" &
mvn exec:java -Dexec.mainClass="ss7fw.SS7FirewallFirstInstance" &
mvn exec:java -Dexec.mainClass="ss7fw.SS7FirewallPerformanceTests"
```

# DiameterFW Performance tests
To measure DiameterFW performance the following commands can be used.

Test 1 DiameterFW instance on localhost:
```
mvn exec:java -Dexec.mainClass="diameterfw.DiameterFirewall" &
mvn exec:java -Dexec.mainClass="diameterfw.DiameterFirewallPerformanceTests"
```

Test 2 DiameterFW intances to measure encryption and signature performance on localhost:
```
mvn exec:java -Dexec.mainClass="diameterfw.DiameterFirewallSecondInstance" &
mvn exec:java -Dexec.mainClass="diameterfw.DiameterFirewallFirstInstance" &
mvn exec:java -Dexec.mainClass="diameterfw.DiameterFirewallPerformanceTests"
```
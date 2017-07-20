# SS7FW

## Build SS7FW
```
cd ./SigFW/ss7fw/ss7fw.ss7fw-core_jar_1.0.0-SNAPSHOT/
mvn clean install -Dmaven.test.skip=true
```

## Run SS7FW
To run SS7FW on the localhost all the following components need to be started
<b>SS7LiveClient/SS7Client -> SS7FW -> SS7Server</b>
```
mvn exec:java -Dexec.mainClass="ss7fw.SS7Firewall"
mvn exec:java -Dexec.mainClass="ss7fw.SS7ClientLiveInput"
mvn exec:java -Dexec.mainClass="ss7fw.SS7Server"
```
To test the encryption/signatures on the localhost the following setup is recommended
<b>SS7LiveClient/SS7Client -> SS7FW#1 -> SS7FW#2 -> SS7Server</b>

```
mvn exec:java -Dexec.mainClass="ss7fw.SS7FirewallFirstInstance"
mvn exec:java -Dexec.mainClass="ss7fw.SS7FirewallSecondInstance"
mvn exec:java -Dexec.mainClass="ss7fw.SS7ClientLiveInput"
mvn exec:java -Dexec.mainClass="ss7fw.SS7Server"
```

## Check logs
```
tail -f ./SigFW/ss7fw/ss7fw.ss7fw-core_jar_1.0.0-SNAPSHOT/ss7fw.log
```

## Replay pcap
```
cd ./SigFW/ss7fw/ss7fw.ss7fw-core_jar_1.0.0-SNAPSHOT/input
mkfifo pipe

tshark -r sigtran.pcap -T ek -x -j " " -l > sigtran.json

cat sigtran.json > pipe
```

## Replay pcap in VM
```
sudo tcpreplay  --intf1=enp0s9 sigtran.pcap
```

## Generate SigFW keys
Optionally modify EncryptionTest.java before
```
mvn exec:java -Dexec.mainClass="ss7fw.tests.EncryptionTest"
```
Copy paste Private Key and Public Key in Base64 encoding into sigfw.json

## Edit config
Edit sigfw.json

Delete sigfw.last before starting SS7FW

## SS7FW API
```
https://<host>:8443/ss7fw_api/1.0/get_status
```

# DiameterFW
Located in diameterfw

Similar functionality and commands

## Build DiameterFW
```
cd ./SigFW/diameterfw/diameterfw.diameterfw-core_jar_1.0.0-SNAPSHOT/
mvn clean install -Dmaven.test.skip=true
```

## Run DiameterFW
To run DiameterFW on the localhost all the following components need to be started
<b>DiameterLiveClient/DiameterClient -> DiameterFW -> DiameterServer</b>
```
mvn exec:java -Dexec.mainClass="diameterfw.DiameterFirewall"
mvn exec:java -Dexec.mainClass="diameterfw.DiameterClientLiveInput"
mvn exec:java -Dexec.mainClass="diameterfw.DiameterServer"
```
To test the encryption/signatures on the localhost the following setup is recommended
<b>DiameterLiveClient/DiameterClient -> DiameterFW#1 -> DiameterFW#2 -> DiameterServer</b>

```
mvn exec:java -Dexec.mainClass="diameterfw.DiameterFirewalFirstInstance"
mvn exec:java -Dexec.mainClass="diameterfw.DiameterFirewalSecondInstance"
mvn exec:java -Dexec.mainClass="diameterfw.DiameterClientLiveInput"
mvn exec:java -Dexec.mainClass="diameterfw.DiameterServer"
```

## Check logs
```
tail -f ./SigFW/diameterfw/diameterfw.diameterfw-core_jar_1.0.0-SNAPSHOT/diameterfw.log
```

## Replay pcap
```
cd ./SigFW/diameterfw/diameterfw.diameterfw-core_jar_1.0.0-SNAPSHOT/input
mkfifo pipe

tshark -r diameter.pcap -T ek -x -j " " -l > diameter.json

cat diameter.json > pipe
```

## Replay pcap in VM
```
sudo tcpreplay  --intf1=enp0s9 diameter.pcap
```

## Generate DiameterFW keys
Optionally modify EncryptionTest.java before
```
mvn exec:java -Dexec.mainClass="diameterfw.tests.EncryptionTest"
```
Copy paste Private Key and Public Key in Base64 encoding into sigfw.json

## Edit config
Edit sigfw.json

Delete sigfw.last before starting DiameterFW

## DiameterFW API
```
https://<host>:8443/diameterfw_api/1.0/get_status
```
# **Chap 7**
## **WireLess LAN**
### **PCF/DCF**
![notes10.1](Images/notes10.1.jpg)
* PCF(Point Coordination Function)
    - Is **contention free**, use **polling**, suitable in **Infrastructure** 
    - Pooling: AP will ask the node 1 by 1, only the one who been ask can transmit data
* DCF(Distributed Coordination Function)
    - Is `Contention-base`, using CSMA/CA
* Point Coordinator(AP)
    - Use to supervise the changing between PCF and DCF
    - `Beacon` will be sent to start PCF, after time up or finish polling, it will send `CF-End`
* Super Frame
    - a cycle of PCF and DCF
### **CSMA/CA**
* IFS: Inter-Frame Space
* SIFS(Short IFS)
    - Highest priority, use at RTS,CTS,ACK(time after data transfer finish, before send back ACK)
* PIFS(PCF IFS)
    - Second high priority, use at PCF method, the time need to wait before transmission
* DIFS(DCF IFS)
    - Third high prioritym use at DCF method, the time need to wait before transmission
* EIFS(Extended IFS)
    - The time need to wait after collision

_**CCA(Clear Channel Assessment)**_
* Step:
    1. CCA, if no -> Step 2 , if yes -> `Wait`
    2. DIFS -> CCA , if no -> Step 3 , if yes -> `Wait`
    3. Random Time/Backoff Time -> CCA, if no -> get to send data , if yes -> `Wait`
### **Extra**
* Beacon
    - Default beacon period is 0.1 seconds
    - Include base station's name, channel, transmission rate
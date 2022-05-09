## **Example of IEEE 802.11b**
![IEEE_802.11b](Images/IEEE%20802.11b_00.png)

## **Chap 7**
### **Ethernet Frames format**
* Ethernet head
    - Physical address
    - Desination MAC address(6 bytes) first, follow by Source MAC address(6 bytes), and follow by Type(2 bytes)
    - Will change on every _**hop**_
* IP head
    - Logical address, protocol type value is _**0800**_
    - Source IP address first, follow by Destination IP address
    - Fixed for end-to-end
![notes9.1](Images/notes9.1.png)
* TCP head
    - Port Number
* Data
    - Segment(Data(Message))
* Trailer
    - To check whether there is any error or not
* (Extra) , Datagram
    - UDP and Payload
#### **Differences of Ethernet 2.0 and IEEE 802.3**
* Ethernet 2.0
    - `|Preamble|Destination MAC Address|Source MAC Address|Etype|Data|FCS`
    - Preamble : _**8**_ bytes, for synchronization of destination clock and source clock
    - Des MAC: 6 bytes 
    - Source MAC: 6 bytes
    - Etype : 2 bytes, if `0800` data = IP, if `0806` data = ARP, `0800` and `0806` both are hexadecimal
    - Data: 46~1500 bytes
    - FCD: 4 bytes
* IEEE 802.3
    - `|Preamble|SFD|Destination MAC Address|Source MAC Address|(Length/Etype)|(802.2/Data)|FCS`
    - Preamble : _**7**_ bytes, for synchronization of destination clock and source clock
    - _**SPD**_: 1 byte, mean preamble ended and start the layer 2
    - Des MAC: 6 bytes 
    - Source MAC: 6 bytes
    - _**Length/Etype**_ : 2 bytes, if `0800` data = IP, if `0806` data = ARP, `0800` and `0806` both are hexadecimal. If `...<= 1518` is Length(a length), if `...>=1518` is Etype(a type)
    - Data: 46~1500 bytes
    - FCD: 4 bytes

### **Extra**
![addr_learning](Images/notes9.2.png)
# **Chap 2**
## **Transmission type**
### **Simplex**
* Only one direction(1 way) transmission, ex: broadcast, television, radio, etc...
### **Half-duplex**
* Two direction(both way) transmission, but only 1 direction at the same time, ex: walkie talkie
### **Full-duplex**
* Two direction transmission and can 2 direction at the same time, ex: phone call

## **Signal**
* Magnitude
    - ex: volume of sound
    - If magnitude is bigger , signal can transmit longer distance
* Frequency
    - ex: 10Hz
    - c(light speed) = f * wavelength , if f is smaller and wavelength is longer, then area covered is bigger
* Phase
    - Phase, ex: difference of delta(t)
* `S(t) = m(t) * cos(2 * pi * f(t) + delta(t))`
* 1024QAM: 1 signal can bring 10 bits. 256QAM: 1 signal can bring 8 bits. 
    - 2^10 = 1024 , 2^8 = 256 || 1024QAM is 1.25 times faster than 256QAM , 10/8= 1.25

## **Modulation**
### **Analog modulation**
* AM
    -Amplitude Modulation, modulate the magnitude of signal, easy to interfere 
* FM
    -Frequency Modulation, modulate the frequency of signal, more resistance to interference 
* PM
    - Phase Modulation, modulate the phase of signal

### **Digital modulation**
* ASK
* FSK
* PSK

_Digitize usually do before transmission, can do something on signal, like: encrypt, make some effect on sound, etc..._

## **Progression of Analog to Digital Signal**
### **Sampling**
* On X-axis, sampling the x-axis of signal in an interval time
* The more sample, more accuracy, but need more time and storage
* Nyquist theorem: `Fs >= 2 * Fm` frequency of sampling have to more than 2 times of maximum frequency of signal
### **Quantization**
* On Y-axis, quantify the amplitude value of sample
* The more bits used, the more similar to original signal, but need more storage and time. 
    - 256(2^8) means use 8 bits/sample , 65536 (2^16) means use 16 bits/sample
### **Encoding**
* For more effective transmission and synchronization of digital signal
* NRZ-L
    - 1 : +V 
    - 0 : -V
* NRZ-I
    - 1 : Invert the V 
    - 0 : maintain the V
* Manchester 
    - self-clocking, faster and less error
    - 1 : +V to -V 
    - 0 : -V to +V
* Differential Manchester
    - 1 : Invert |(+V to -V) to (-V to +V)| or |(-V to +V) to (+V to -V)|
    - 0 : Maintain (+V to -V) or (-V to +V)
* MLT-3
    - Step: +V --> 0 --> -V --> 0 --> +V
    - 1 : Move 1 step
    - 0 : Maintain
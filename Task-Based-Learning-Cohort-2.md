
###  **EV1527 Waveform Pattern generation using AFG & Arduino**

* The EV1527 is a common ASK/OOK (Amplitude Shift Keying / On-Off Keying) RF encoder used in remote controls, typically operating near 433.92 MHz. Generating this signal requires a device that produces high-frequency RF signals, usually in the hundreds of MHz range, with modulated digital data matching the EV1527 protocol. Following activity covers generating the EV1527 baseband pattern using AFG and Arduino. The baseband pattern is transmitted via FS1000A RF TX and received by an RF RX module for display on an oscilloscope.

* The packet stucture of the baseband signal is as below
> <img width="585" height="276" alt="image" src="https://github.com/user-attachments/assets/8d2b6a14-2c29-4741-a533-788de6f2b2c7" />

Typical implementations use roughly 300 µs and 900 µs pulses, although the actual timing varies with the oscillator and implementation

* The above baseband signal is then OOK modulated by 433.2 MHz
> <img width="360" height="180" alt="image" src="https://github.com/user-attachments/assets/3b9109fc-9b9b-46a5-b467-713069a86546" />


* FS1000A RF Module:
> > Connect the FS1000A RF Module as follows for TX and RX.
> > TX connects to the AFG or  (The RF TX module connects to the Baseband pattern generator source)
> > Connect RX to the oscilloscope to verify the pattern

<img width="1009" height="672" alt="image" src="https://github.com/user-attachments/assets/4ff2a743-f000-410f-960a-789c7ff7f2ae" />
* Pattern Generation using Arduino:

* Install Arduino IDE

* Select the Board as Arduino nano and com port for serial

* Run the following code to generate a single EV1527 pattern using Arduino(Observe on oscilloscope).
[Arduino_EV1527.txt](https://github.com/user-attachments/files/32255300/Arduino_EV1527.txt)


* This generates static pattern for 24 bit code= 0x3802063C

* Observe the encoded and decoded signal using a LA or oscilloscope 
You can use the RF protocol to control Relay by decoding it with another Arduino ( or any redimade decoder ) 

<img width="540" height="540" alt="image" src="https://github.com/user-attachments/assets/2656ebd2-8f01-43cb-bffe-c7085777f1b5" />

 * A popular kit is below 
https://www.amazon.in/Hexonix-Universal-Wireless-Receiver-Transmitter/dp/B0H7K16J61

###  **EV1527 Waveform Pattern generation using AFG & Arduino**

* The EV1527 is a common ASK/OOK (Amplitude Shift Keying / On-Off Keying) RF encoder used in remote controls, typically operating near 433.92 MHz. Generating this signal requires a device that produces high-frequency RF signals, usually in the hundreds of MHz range, with modulated digital data matching the EV1527 protocol. Following activity covers generating the EV1527 baseband pattern using AFG and Arduino. The baseband pattern is transmitted via FS1000A RF TX and received by an RF RX module for display on an oscilloscope.

* The packet stucture of the baseband signal is as below
> <img width="585" height="276" alt="image" src="https://github.com/user-attachments/assets/8d2b6a14-2c29-4741-a533-788de6f2b2c7" />

Typical implementations use roughly 300 µs and 900 µs pulses, although the actual timing varies with the oscillator and implementation


* FS1000A RF Module:
> > Connect the FS1000A RF Module as follows for TX and RX.
> > TX connects to the AFG or  (The RF TX module connects to the Baseband pattern generator source)
> > Connect RX to the oscilloscope to verify the pattern

<img width="1009" height="672" alt="image" src="https://github.com/user-attachments/assets/4ff2a743-f000-410f-960a-789c7ff7f2ae" />

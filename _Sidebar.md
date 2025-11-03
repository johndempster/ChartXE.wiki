**Setting Recording Channels**

Select **Setup > Recording..** to set up the input channels, scaling factors and sampling rate.



Record Settings

**No. Channels:** Sets the number of input channels to be recorded, up to a maximum of 4.

**Sampling Interval:** Sets the time interval (msecs) between samples for each channel (The minumum interval is 1 x No. of Channels msecs.) The sampling interval should be chosen to ensure that there are a sufficient number of samples taken to allows accurate measurement of the fastest changing part of the signals being studied. (A sampling interval of 10 msec is usually sufficient for most purposes).

**Digital LP Filter:** Sets the cut-off frequency (Hz) of Chart's has a low pass digital filter algorithm which can be used to smooth the the stored recordings. The cut-off frequency (Hz) can be set using this entry. The lower the cut-off frequency the greater the smoothing. 

**Back-up:** If the backup **Enabled** option is ticked, Chart makes a back-up copy (same name as the data file but with a .BAK file extension) of the data file at intervals defined by the **Interval** setting during recording. (Note. Use of this option is advisable when very long duration recordings (e.g. hours) are being acquired).

**Channel Settings Table**

The channel settings table indicates the input channels which are in use and defines the names, units, amplification and scaling factors for each channel.

**Ch.:** The I/O panel channel number (0, 1, 2, 3.).
 
**Name:** The channel name. which is displayed along side each trace on the screen and on hard copies. Names can be up to 4 letters.

**Volts/Unit:** The channel calibration factor (Volts per Unit) which scales the signal from volts to the units defined below.

**Amp. Gain:** The gain factor for any external amplifier that might be used to amplify the transducer signal before it is digitised.

**Units:** The physical units of the signal being measured by the transducer. (E.g. in the case of muscle tension units this might be grams). The units names can have up to 4 letters.

**I/P Range:** Sets the input voltage range of the A/D converter for each signal channel. (Ranging over a 100-fold from 5V to 50mV.) 

Notes. 
(a) The default table settings are to display signals in terms of millivolts (mV) with no amplification (i.e. an amplifier gain of X1). The calibration factor is thus set to 0.001 (i.e. 0.001 Volts / mV )
(b) The Calibrate menu option sets the calibration factor column automatically, calculating it from the measured calibration signal and the calibration value entered at that stage. If you alter the value in that column you will have to re-calibrate.

Chart’s heart rate processor computes the beat-by-beat heart rate from an electrocardiogram (ECG) signal in real time and stores it in another channel along with the ECG.

To enable heart rate processing :

1. Configure Chart to have two inputs channels - one will be used to record the ECG, the other to store the heart rate. (Recording.. (Setup))
2. Make the appropriate connections to record an ECG signal on input channel AI0. Set the units of Ch.0 to “mV” and the appropriate amplifier gain factors in the channel settings table as used by your amplifier.
3. Enable and configure the heart rate function using Computed channels.. (Setup) 
4. Select Ch.0 as the **Get From** Channel and Ch.1 as the **Store In** channel. 
5. The largest component of the ECG waveform is the R-Wave. Chart uses this as a reference point to detect heart beats. Set the R-Wave detection threshold to about 25-50% of the peak amplitude of the R-Wave. (Values should be around 0.5-1.0 mV)
6. Set the Max H.R. Scale value to define the upper limit of the computed heart rate range. (Default is 200.).
7. Check the **In Use** box to activate the heart rate function. 
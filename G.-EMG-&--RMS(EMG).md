Chart’s RMS function computes the averaged root mean square of an electromyogram (EMG) signal in real time and stores it in another channel. The averaged RMS provides a signal whose amplitude is proportional to the amount of muscular activity.

To enable the RMS function:

1. Configure Chart to have two inputs channels - one will be used to record the EMG, the other to store the RMS signal (Recording.. (Setup))
2. Make the appropriate connections to record an EMG signal on input channel ADC0. Set the units of Ch.0 to “mV” and the appropriate amplifier gain factors in the channel settings table as used by your amplifier.
3. Enable and configure the RMS function using Computed channels.. (Setup) 
4. Select Ch.0 as the Get From Channel and Ch.1 as the Store In channel. 
5. Set the number of sample points to be used in computing the running average of the RMS signal. The larger the number of points the smoother the signal. (The default is 10 and the maximum is 100).
6. Check the In Use box to activate the RMS function. 

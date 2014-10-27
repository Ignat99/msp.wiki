    float fmconstant = samplerate * 50.0e-6;  // for pre-emphisis filter.  50us time constant
        int clocksPerSample = 22500.0/samplerate*1400.0;  // for timing
 
        datanew = (float)(data)/32767;
 
        float sample = datanew + (dataold-datanew) / (1-fmconstant);  // fir of 1 + s tau
        float dval = sample*15.0;  // actual transmitted sample.  15 is bandwidth (about 75 kHz)
 
        int intval = (int)(round(dval));  // integer component
        float frac = (dval - (float)intval)/2 + 0.5;
        unsigned int fracval = frac*clocksPerSample;
        
No, it's all the same FIR) Do not use old output value ... But somehow he strangely written, that normal recording of this filter:

    y[n]=x[n](1-f)+x[n-1]*f

Here, y [n] - the output sample, x [n] - the input, x [n-1] - last input, f - factor 1 / (1-fmconstant).

    ffmpeg -i 1.mp3 -f wav -acodec pcm_s16le -ar 22050 -ac 1 — | sudo ./pifm — 200.0
    mplayer -quiet -vo null -vc dummy -af resample=22500,pan=1:0.5:0.5,format=s16ne -channels 1 -ao pcm:waveheader:file=«rawaudio.wav» 1.mp3



* [1](http://habrahabr.ru/post/166851/)
* [hackaday.com](http://hackaday.com/2012/12/10/transmit-fm-using-raspberry-pi-and-no-additional-hardware/)
* [nRF24LE1](http://habrahabr.ru/post/210974/)

# Z-wave

* [4](http://habrahabr.ru/post/174825/)
* [5](http://habrahabr.ru/post/217765/)
* [6](http://habrahabr.ru/post/180749/)

# See also

* [[Mesh Net]]
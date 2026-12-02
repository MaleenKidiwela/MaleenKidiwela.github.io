

minimizing rms of the signal by making tiny adjustments to the scaling 
demean and try to minimize the dip in the spectrogram smaller
maybe figure out filtering in the band that works
make psd difference small as possible focusing on the dip in the middle 

are the instruments leveled?
3D rotation to minimize the diffference - to make the vertical truely vertical, and horizontals truly horizontal (using the Average G) reading 0 and reading 1 
Need to show the G value for each channel before taking the DC off



in fig1_minute_all_sensors_0.1-1Hz figures - move the CZMID to the bottom and remove GSSM01 in the 0.1-1 HZ
get rid of red line in psd difference figures

we should demean before filtering in



  **COBSO** **seismometers** **(BH** **channels):** **converted**
  
  The broadband seismometer records ground velocity in counts. The conversion removes the instrument response and differentiates in one step, in the frequency domain:

  1. **Take** **the** **window:** for the minute plots, the 60 s minute plus 60 s padding on each side. Remove the mean and taper only the padding.
  2. **FFT.**
  3. **Divide** **by** **the** **acceleration** **response:** from the StationXML, using obspy get_evalresp_response_for_frequencies(..., output='ACC'), in counts per m/s² (lib.acc_response). That response includes the poles and zeros, all the gains and the digitizer's FIR filters. Since R_acc(f) = R_vel(f) / (i2πf), dividing by it does the deconvolution and the differentiation together.
  4. **Band-pass:** multiply by a band taper (for 0.1–1 Hz, it ramps up from 0.07 to 0.1 Hz and down from 0.92 to 1.08 Hz). This also removes the very low frequencies, where dividing by a tiny response would blow up noise, so no water level is needed.
  5. **Inverse** **FFT:** keep the middle 60 s and convert to µm/s².
  

  This is zero-phase, so there's no timing distortion. The PSDs and the match-vs-frequency plots do the same thing:
  - **PDF/PSD** **plots:** obspy's PPSD divides by the velocity response and multiplies by (2πf)².
  - **Match-vs-frequency** **plots:** each 205 s segment's FFT is divided by the acceleration response.
  - 
  **Titan** **accelerometers** **(HN** **channels):** **already** **acceleration**


  1. **Decimate:** 200 Hz to 40 Hz with a zero-phase FIR filter (1001 taps, cutoff 18.5 Hz), so they line up sample for sample with the GSSMs.
  2. **Divide** **by** **the** **gain:** 2.03 × 10⁵ counts per m/s². The response is flat within 0.16 dB up to 20 Hz.
  3. **Minute** **plots** **only:** also divide by the normalised full response, which removes a constant ~0.5 ms filter delay.


In fig5 and fig6, both traces are demeaned before any filtering. Every sensor goes through the same order in s19_minute.py:

  1. **Cut 3 minutes:** the plotted minute plus 60 s of padding on each side.
  2. **Demean:** subtract the mean of that 3-minute window.
     - GSSM02: s19_minute.py:38 (v-=v.mean(0))
     - CZMID Titan: s19_minute.py:29 (v-v.mean())
     - The seismometer version does the same at line 34.
  1. **Taper:** only the 60 s pads; the plotted minute isn't tapered.
  2. **FFT,** then the GSSM sub-sample time shift or the Titan response removal.
  3. **Band-pass:** multiply by the 0.1–0.5 Hz frequency-domain taper (s19_minute.py:20).
  4. **Inverse** **FFT,** keeping the middle 60 s (s19_minute.py:40).


**GSSM03** **may** **be** **miscalibrated.** Its total gravity reads 9.965 m/s², compared with 9.80–9.81 m/s² for the other three. That suggests GSSM03's vertical gain is about 1.6% high. It's worth. A gain error like that would add to GSSM03's vertical difference from CZMID, consistent with its weaker vertical match (−22 dB, against −28 dB for GSSM02).
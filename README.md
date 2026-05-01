# Valve-Amplifier-Emulation-with-Waveshaping

DSP Emulation of Valve Amplifier

This software uses a waveshaping algorithm for use with the ADSP-BF706 EZ-KIT hardware. A 6th order polynomial fit was applied to a distortion curve obtained from the output of a constructed valve amplifier. This polynomial fit is applied to the input data in this algorithm, giving an output that simulates the distortion of the valve amplifier. 

This software can be run on Crosscore Embedded studios with the ADSP-BF706 EZ-KIT hardware. Once the unit is plugged into the computer, build the project and select Debug As > Application with CrossCore Debugger. Press 'Resume' for the program to take effect.

The software is a simple input-output function. The desired input is plugged into the Line In socket with an aux cable, and the Line Out socket is plugged into a linear amplifier. Once the software is running, the distortion effect will be applied to any input audio played.

One limitation of this software is that the input gain is not finely tunable.

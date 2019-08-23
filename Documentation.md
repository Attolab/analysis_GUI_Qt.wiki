# Introduction
This program is a graphical user interface (GUI) to perform a quick analysis of a RABBIT trace.

# Input
Each scan should be saved in a folder containing one file per delay.

The naming of the files should be:

ScanFile0001.txt for the first delay

ScanFile0002.txt for the second one, and so on…


Each file should contain the spectrum registered by the oscilloscope at a given delay. In the first column the time axis (from the time of flight spectrometer, giving the energy axis), in the second column the signal strength (voltage). Points and coma should be supported.

![](https://i1380.photobucket.com/albums/ah195/quantummmphoto/Capture_zps0jlktrsh.png)

# Basic usage

Once you have run the program you should get this view

![](https://i1380.photobucket.com/albums/ah195/quantummmphoto/Capture_2_zpse62q60ey.png)

The left column contains all the global variables.

There are two tabs
* First tab _Energy Calibration_ is used to calibrate the conversion between the time of flight (TOF) and the energy of the electrons.
* Second tab _RABBIT_ performs the analysis

## Energy calibration

Start with _Energy Calibration_ and check in the right column that the entered parameters correspond to your experimental conditions. In particular : _TOF length_, _Ret. pot._ if you used a retarding potential, _lambda_ the central wavelength of the IR field, the gas used, and _1st harm._ the first harmonic considered.

Click on _Load data_ and go to your data folder. Select an arbitrary file and click _Open_. You should now see your oscilloscope spectrum in the top window.

If the spectrum is upside down your can reverse the ordinate axis by clicking _\*(-1)_ button.

Then click _Remove background_.

Click _Set threshold_ and in the top window. A black horizontal line should appear. Then click _Find peaks_.

![](https://i1380.photobucket.com/albums/ah195/quantummmphoto/Capture_3_zpspjm22zxy.png)

The program will try to find some local maxima above the threshold you fixed by the black line. The red circles give those local maxima. They will define the positions of the harmonics.

Click _Add peak_ if you want to manually add a position of an harmonic.

It is rather recommanded to use a spectrum with low sidebands (SB) to perform this calibration step. But if you have a spectrum with high sidebands you can click _With sidebands_ and have a red circle for each harmonics and SB. It is not needed to get all of them.

Once it is done click _TOF to energy_. In the bottom window you will get your signal in an **energy** axis. Check that the first peak corresponds to the energy of the first harmonic you considered (e.g. H13 should be around 20 eV).

![](http://i68.tinypic.com/2hicdp4.png)

Click _Export calib_ and save your calibration file in your data folder.

This calibration procedure has to be performed only once per RABBIT trace since you will be able to load directly the calibration file at the beginning of the next step.

## RABBIT

Click _RABBIT_ tab.

Check that _scan steps_ corresponds to the step size of your delay stage. Note that it is taken into account that the light is reflected back and forth on the mirror. So the delay step is given by 2/c * _scan step_.

Click _calib_ and select the calibration file that has been generated in the last step.

Click _data_ and select any other file.

Now in the main window you should see the RABBIT trace. If you want to perform signal treatment click _smooth_, _normalize_.

Give the number of sidebands that you want to consider and click _select bands_. A new window appears, click _theory_. The white vertical lines represent the energy bands attributed to each sideband. By default the signal will be integrated over each band. Click _Done_.

![](http://i65.tinypic.com/nz378m.png)

In the _RABBIT_ box click _Normal_. The bottom left window displays the measured phases of the sidebands, which corresponds to the phase difference between two consecutive harmonics : phase_SB_2q = - phase_harm_2q+1 + phase_harm_2q-1.
The bottom right window displays the Fourier transform of each sidebands.

![](http://i63.tinypic.com/2qlu4xl.png)

In the _Plot_ box click _SB vs delay_ if you want to get the signal of each sideband depending on the delay, and the corresponding fit.

![](http://i68.tinypic.com/dow41l.png)

Click _Pulse in time_ if you want to get the temporal reconstruction of the attosecond pulse train.

![](http://i68.tinypic.com/ayob5f.png)

Nice ;)

# Variables
Those variables are defined in _glob\_var.py_

* **HEV** _Planck constant in eV.s_
* **cur_nu** Central frequency of the infrared (IR) field in Hz


**HEV** * **cur_nu** = energy of an IR photon in eV

***

* **delay_vect** _delay axis in femtoseconds (fs)_
* **energy_vect** _energy axis in eV. It starts at_ **elow** _and stops at_ **ehigh**. [ 18.59762961  18.60762961  18.61762961 ...,  80.56762961  80.57762961
  80.58762961]

* **rabbit_mat** _rabbit_mat[arg_delay, arg_energy] gives the signal at the energy energy_vect[arg_energy] at delay delay_vect[arg_delay]_

***

* **first_harm** _(odd) number of the first harmonic considered (in general 13)_
* **bandsnb** _number of sidebands selected_
* **peak_phase** _array storing the phase of each sideband. [phase_SB_14, phase_SB_16, …]. The intensity of the sidebands are fitted with A + B\*cos(2\*omega\*delay + phase_SB)_
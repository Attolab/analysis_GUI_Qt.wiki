# Introduction
This program is a graphical user interface (GUI) to perform a quick analyse of a RABBIT trace.

# Input
Each scan should be saved in a folder containing one file per delay.

The naming of the files should be:

ScanFile0001.txt for the first delay

ScanFile0002.txt for the second one, and so on…


Each file should contain the spectrum registered by the oscilloscope at a given delay. In the first column the time axis (from the time of flight spectrometer, giving the energy axis), in the second column the signal strength (voltage). Points and coma should be supported.

![](http://i63.tinypic.com/2rwoje1.png)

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
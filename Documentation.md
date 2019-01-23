# Variables

**HEV**

Planck constant in eV.s

**cur_nu**

Central frequency of the infrared (IR) field in Hz.

HEV*cur_nu = energy of an IR photon in eV.

**delay_vect**

delay axis in femtoseconds (fs).

**energy_vect**

energy axis in eV. It starts at elow and stops at ehigh.

[ 18.59762961  18.60762961  18.61762961 ...,  80.56762961  80.57762961
  80.58762961]


**rabbit_mat**

rabbit_mat[arg_delay, arg_energy] gives the signal at the energy energy_vect[arg_energy] at delay delay_vect[arg_delay]

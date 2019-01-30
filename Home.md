# MUSIC

MUSIC is an API allowing large scale neuron simulators using MPI
internally to exchange data during runtime.  MUSIC provides mechanisms
to transfer massive amounts of event information and continuous values
from one parallel application to another.  Special care has been taken
to ensure that existing simulators can be adapted to MUSIC.  In
particular, MUSIC handles data transfer between applications that use
different time steps and different data allocation strategies.

# Documentation

* The [MUSIC manual](files/music-manual.pdf).
* A [paper](https://doi.org/10.1007/s12021-010-9064-z) describing NEST/MUSIC and NEST/MOOSE coupling.

# Examples

* Please find examples of MUSIC isage in the examples directory of the MUSIC distribution.
* NEST users can find examples of how to use MUSIC with NEST in the directory examples/nest/music in the NEST distribution.
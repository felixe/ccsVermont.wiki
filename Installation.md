# Installation 

Here we describe the installation steps required for Vermont. We assume that source code of has bee downloaded from [[here|download]].

* The following tools and libraries are needed for Vermont (including header files). In parenthesis you will find versions that Vermont has been tested with (on Debian 8 and Ubuntu 16.04), but also other versions might work.
    * gcc (4.9,5.4)
    * cmake (and ev. 'cmake-curses-gui')
    * libpcap-dev
    * libpcre3-dev
    * libboost-all-dev (1.55,1.58,1.62)
    * libxml2-dev
    * libsctp-dev (optional)
    * postgresql (>= 8.3, optional)
    * mysql (optional)
    * libpq (optional)

* Go into the Vermont directory and execute ''cmake .'' to check for unresolved dependencies for compilation of Vermont.
* Edit compilation parameters, most convenient way is by executing ccmake .
* Compile Vermont with make (on a multiple core system, ''make -jX'' triggers a parallel build with X parallel processes)
* Execute Vermont with example configuration and a little more information than usual (parameter -d): ''./vermont -f configs/example.xml -d''

NOTES: 
* c++11 eleven is required, with gcc 5.4 it is required to set the compile flag -std=c++14 (the "CMAKE_CXX_FLAGS" field in cmake)

## High-speed packet capturing
For high-speed packet capturing and IPFIX aggregation we are using the PF_Ring DNA driver suite from ([Ntop](www.ntop.org)).
It is implemented in the module libzeroObserver.

BEWARE that pfring 'DNA' libzero is by now superseeded by pfring 'zerocopy'. DNA is only supported up to pfring Version 6.2.0, and this version of pfring requires a kernle <= 3.2. If you enable the pfring support in cmake you have to place a compiled (for your kernel) version of pfring 6.2.0 at ../PF_RING relatively from the cmake directory (tipically the Vermont directory).
Implementation of pfring zerocopy in the observer module is in the making...

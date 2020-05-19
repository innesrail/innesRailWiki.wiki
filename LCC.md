# Layout Command Control (LCC)

The NMRA Layout Command Control standards are based on the [OpenLCB](www.openlcb.org) project.

LCC provides a bus for *nodes* to communicate.  This allows communication between multiple components controlling a layout.  LCC complements DCC, it does not replace it, but an implementation may choose to move some component control, such as signals and points, from DCC to LCC.

LCC uses **CAN** bus technology.  CAN is an industry standard protocol, which is used across a number of industries.  It provides an efficient mechanism for nodes on the bus to reliably communicate in potentially electrically *noisy* environments at high network utilisation, so is an ideal technology to use for layout control.

## Workshop/talks

- [LCC - Build a layout clinic](https://www.youtube.com/watch?v=00pYUJ7xqSo)
  - [file to accompany video](https://drive.google.com/file/d/0B-ixv6INHGIoQVNDdlFPaDBTcjA/view)
- [LCC talk](https://www.youtube.com/watch?v=P23-EuZ7AkU)
- [Basics of LCC](http://www.rr-cirkits.com/Clinics/MER-2016-LCC.pdf)

## Open source projects

- [OpenMRN](https://github.com/bakerstu/openmrn)

## OpenLCB unique ID range

I have been assigned range __05 01 01 01 5A *__
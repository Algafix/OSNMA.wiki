Concept
===

OSNMAlib is not a GNSS receiver, hence it piggybacks on a full-featured GNSS receiver to work. From this receiver, OSNMAlib needs the navigation bits transmitted by the satellites, the ID of the satellite that transmitted the data and the GNSS time.

The reception of the GNSS time is key because is the only way OSNMAlib can track time. OSNMAlib receives the navigation bits in nominal pages (also called double pages) and expects these to come timestamped.

The time indicated in each epoch shall never go back, it must always be equal to or greater than the time indicated in the previous epoch.


Implementation
===

`DataFormat` object
---


Iterator
---







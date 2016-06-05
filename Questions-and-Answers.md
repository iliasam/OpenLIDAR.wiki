##  1. Why the whole scanning head is rotating, can't we use rotating mirror for scanning?
Yes, it is possible to use rotating mirror to scan space. But most of all triangulation lidars have big space between laser and lens, so the mirror must be big (in case of 360deg scanning).
Picture?

## 2. There are a lot of cheap CCD from scanners or barcode readers. Can't we use some of them?
No. All that sensor are big (so the big lens needed), low sensitive, have low readout speed (< 5 MHz). Also, CCD sensors are difficult to control - they need high voltages and two-phase clock signal.

## 3. Is it possible to use matrix image sensor and "line" laser to get 3D scanner?
Yes, it is possible, but the scanning speed will be very low. That's because of low speed of matrix image sensors (<200 FPS). Linear sensor can be much faster - more than 2000 readings/sec.
Also, the dataflow from matrix will be very big, so it would be need FPGA to process data.
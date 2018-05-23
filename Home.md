# Welcome to the cuckoo_time_translator wiki!

## Example plot
!["Point Grey Chameleon3 timing"](images/chameleon10kHz-with-legend.png "Point Grey Chameleon3 timing")

This example shows the receive time (red) and translated hardware time (green) offsets of a Point Grey Chameleon3 camera connected through USB3 (through one hub).
Ground truth (blue) is taken from the camera's strobe signal.

## References:
TODO

## Usage Examples (ROS sensor drivers)

* [Point-Grey-Camera-ROS-Driver](Usage-Example-Point-Grey-Camera-ROS-Driver)
* [Realsense-ZR300](Usage-example-Realsense-ZR300)
* https://github.com/ethz-asl/LMS1xx/tree/feature/useCuckooTimeTranslator
  * This changes the start time assignment (was necessary for our LMS151 devices): https://github.com/ethz-asl/LMS1xx/tree/feature/useStartTimestampFromPreviousPackage
* https://github.com/ethz-asl/urg_node/tree/feature/useHardwareTime
* [Leica Total Station Interface (Python)](https://github.com/ethz-asl/leica_totalstation_interface/pull/18/files)

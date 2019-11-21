## System Specifications
#### MD50
* CPU Intel(R) Xeon(R) W-2135 CPU @ 3.7Ghz x6 (x2 hyper threaded)
* GPU GTX 1080 Ti
* RAM 32 GB (DIMM, 2667MT/s, DDR4)
* VRAM 11 GB

#### VISUALIZATION SERVER (VS)
* 2x Intel Xeon Gold 6148 2.4GHz, 20C/40T, 10.4GT/s 2UPI, 27M Cache, Turbo, HT (150W) DDR4-2666
* 2x PNY NVIDIA RTX-8000 NVLINK (2x48 GB extended VRAM)
* 24x 64GB LRDIMM, 2667MT/s, Quad Rank (1.5 TB)
* 1x 1 Intel X710 Dual Port 10Gb Direct Attach, SFP+
* 4x 3.2TB NVME in raid0 (/nvme)
* Direct acces to the Peregrine storage (/home, /data, /scratch)

## I/O
The test here makes use of a 1.5 GB xtc and a 89 MB gro.
Opening a gro, xtc in VMD 1.9.4 containing 253 frames and 1,343,450 beads.

### Loading a trajectory in VMD 1.9.4
#### MD50
Info) Using plugin xtc for coordinates from file traj_md_no_W_ION.xtc
Info) Coordinate I/O rate 10.1 frames/sec, 155 MB/sec, 24.9 sec

#### VSperegrine
Info) Using plugin xtc for coordinates from file traj_md_no_W_ION.xtc
Info) Coordinate I/O rate 8.18 frames/sec, 125 MB/sec, 30.8 sec

#### VSlocal
**THIS IS NOT TESTED YET**

#### VSnvme
Info) Using plugin xtc for coordinates from file traj_md_no_W_ION.xtc
Info) Coordinate I/O rate 8.18 frames/sec, 125 MB/sec, 30.8 sec

### Copying times for file transfer
Copying the gro and xtc to the md-fw → Peregrine = 16 sec
Copying the gro and xtc to the Peregrine → VSnvme =  2 sec

### CONCLUSION
Opening a file at the visualization server actually takes longer than on our local machines. There is no difference observed between the NVMe and peregrine spinning disks. The fact that the peregrine spinning disks are a bit slower is understandable due to the fact that the drives are not in the node itself. However, the NVMe should be in the node itself and should outperform our local spinning drives by a non-trivial amount. Therefore there appears to be something wrong with the current set-up/utilization of the NVMe drives.
Rendering a single frame

## In-memory OPTIX raytracing with Chalky VDW 2.0 + AO (60) + AA (60) + Shadows, frame 0 
*Remember trash in trash out. You do not want to have high resolution noise which is not important for our data. This will allow you to compress you images in a much nicer manner. This is extra important for video!*

#### MD50
7.47 sec

#### VS
0.81 sec

### Conclusion
The difference in rendering speed is very close (a bit more) to the expected 8x speedup due to the RTX architecture. It appears that the RTX is being recognized and used properly.

## Testing the NVLINK VRAM communication between the two graphic cards on the VS
**THIS HAS NOT BEEN DONE YET**
# Introduction
Rendering using TachyonInternalOptixRTX can be extremely useful to illustrate complex data. The ambient occlusion with shading and depth, together construct an image which is very close to microscopy images. Therefore many people would immediately understand how to interpret your image, if rendered well. In this WIKI we will show how to get as close as possible to this goal.

## Table of Contents
* Getting Started
* Using OptixRTX
* Basic Rendering Settings
* Monitoring Tools

## Getting Started
At the time of writing the newest pre-compiled VMD binary is 1.9.4a42. This binary has been tested relatively well and although it is not bug free, we can work with it pretty well. Different versions including 1.9.4a42 can be found at the path specified below.

`/software/software/VMD/TARGET_VERSION/bin/vmd`

For the past months/year there have been issues with the NVIDA drivers and VMD regarding OptixRTX rendering and for now there is no version of VMD which can do all features of the non-RTX Optix GPU rendering. However, knowing how to work around those problems can have a pretty relevant impact on rendering/analysis performance. If for you performance is not that important and you just want to work with your large systems in the first place, the  two lines below should be placed in your `~/.bashrc` (changes to the bashrc are only active after restarting the terminal). The first line disables the RTX acceleration of InternalGPU rendering. The second line makes it so that interactive rendering works as intended (only one GPU is used for computation and the other one is used for showing the rendering results in real time). Not using the second line will result in a black screen in the interactive rendering.

`export VMDOPTIXNORTX=1` turn off OptixRTX

`export VMDOPTIXDEVICEMASK=0x2` use second video card for interactive rendering

## Using OptixRTX
Turning OptixRTX usually decreases rendering times roughly 8 times. This can be especially relavent when rendering videos. For now there is a memory piling issues in VMD which causes consecutive frames to be stored in the GPU and never released. Depending on the amount of frames you would render eventually every system would fill up the 96 GB of VRAM available. To prevent this piling up of old render information, we can set a flag that tells the GPU to force memory dumping as soon as it is finished with using the geometry (doing some rendering). However, this logically has some consequences on renders which rely upon multiple frames (e.g. trajectory averaging). Nevertheless, this workaround should work pretty much perfect as long as you have no multi-frame dependencies. As before the following lines should be added to your `~/.bashrc`.

`export VMDOPTIXNORTX=0` turn on OptixRTX

`export VMDOPTIXDESTROYCONTEXT=1` force dump geometrical data after render a frame

`export VMDOPTIXDEVICEMASK=0x2` use second video card for interactive rendering

## Basic rendering settings and procedures
Without getting too technical we will show some rendering settings that will help you getting a better image quality. They are not always needed, but if they aren't needed they hardly delay your workflow. Whereas not having them when you do need them will severely drag you down if you do not know what you are doing (it just takes a lot of experience and reading). We will cover rendering at any resolution using GPU acceleration (if possible) with all fancy options such as Depth of Field (DoF), Shadows, Ambient Occlusion, Perspective and Depth-Cueing. These settings should be ran in the VMD `terminal` or added to your `~/.vmdrc`.

`render aasamples TachyonLOptiXInternal 3000` dependent on the severeness of DoF, but a solid standard

`render aosamples TachyonLOptiXInternal 1` every aasample comes with 1 aosample, which gives 3000 aosamples

`set env(VMDOPTICXIMAGESIZE) "x y"` the resolution (x, y) in pixels, this only affects OptixRendering (both with and without RTX)

## Monitoring tools
It is highly recommended to have some secondary terminals open to monitor CPU GPU RAM and VRAM usage. This to see if all resources are utilized and to make sure you are not running out of (V)RAM. Since the system has 1.5TB of RAM it is pretty hard to run dry. However, the total VRAM is only 96GB (2x 48GB) which is much easier to fill. Filling up RAM causes unbearable system slow down. Filling up VRAM causes the GPU to dump the task (a not so nice crash potentially affecting other graphical applications). Both situations are highly undesirable. It is much better to stop whatever you are than letting the (V)RAM run out!

`watch nvidia-smi` videocard(s) monitoring tool for NVIDIA

`htop` CPU/Memory/process display
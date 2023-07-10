# Automatic image and video capturing of body plans

## Image capturing

### Description

These are the instruction to enable the automatic capturing of images of the body plans from 4 different angles. 

### Instructions

* Set the `#isScreenshotEnable` variable to `true` in your parameters file.
* Set the `#imageRepository` variable to the repository of the images.
* Make sure that the scene used is `ARE_arena.ttt` or `ARE_empty.ttt` in your parameters file.
* Run your experiment. The images are captured when initializing the simulation.

## Video recording

### Notes:
* This mode makes use of simSetBoolParameter(sim_boolparam_video_recording_triggered,1)
* Recording videos only work before the simulation starts.
* It does not work in "headless" mode or -h mode.
* The videos are placed in the CoppeliaSim directory with a default name with the date.
* The video is recorded from the default camera in the scene.

### Instructions
* Set the #isVideoRecordingEnable variable to true in your parameters file.
* Make sure the experiment is running in normal mode and not in headless mode.
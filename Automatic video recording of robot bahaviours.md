# Automatic video recording of robot bahaviours

## Notes:
* This mode makes use of simSetBoolParameter(sim_boolparam_video_recording_triggered,1)
* Recording videos only work before the simulation starts.
* It does not work in "headless" mode or -h mode.
* The videos are placed in the CoppeliaSim directory with a default name with the date.
* The video is recorded from the default camera in the scene.

## Instructions
* Set the #isVideoRecordingEnable variable to true in your parameters file.
* Make sure the experiment is running in normal mode and not in headless mode.
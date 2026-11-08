# Far Far VR v0.4.20 - OpenXR pose recovery

- Far Far West's D3D12 OpenXR path can now refresh the pose for a late frame using that frame's own render snapshot. The newer frame counter and game-thread tracking state stay intact.
- The patch applies when submission trails by one or two frames and the queued stereo snapshot still matches. It keeps the existing recovery path for other cases.

A headset playthrough of the candidate showed fewer recurring stale-pose warnings and the player reported smoother performance. The sessions used different maps and graphics settings, so they do not establish an FPS gain.

Existing installs can download the update under **Updates**. Close the game and reopen the launcher to install it. For a fresh install, extract the complete **FarFarVR-v0.4.20.zip** and open **Far Far VR.exe**.

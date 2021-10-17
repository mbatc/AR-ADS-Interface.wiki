Places a mesh over the dashboard of a car in the real world with the use of an image tracker. This mesh will be used to help place the HMI around a car dashboard as the Hololens is incapable of registering the dashboard by itself.

**When downloading the project from the repository, the .tgz file has not been included due to the size of the file. This file has been uploaded onto the google drive instead. This file should be placed in the folder UnityProject/Packages for the Vuforia mechanics to work.**

## Image Tracker
For a mesh to be placed on the dashboard, a image tracker needs to be added to the scene. The mesh of the dashboard should be added as a child of the image tracker. Align the dashboard so that the image tracker should align with a copy of the image in real life. 

<p align="center">
  <img src="https://github.com/mbatc/AR-ADS-Interface/blob/e5aacdb96563733977ae3b793e91c514c0edb465/Docs/img/Image-Target-Setup.PNG" width="100%"/>
</p>

An image needs to be selected for the HoloLens to track.

<p align="center">
  <img src="https://github.com/mbatc/AR-ADS-Interface/blob/e5aacdb96563733977ae3b793e91c514c0edb465/Docs/img/Image-Target-Object.PNG" width="25%"/>
</p>

Once an image has been assigned to the image tracker. A printout of the image will need to be placed in the desired location of a car dashboard. When the HoloLens detects the chosen image in the real world, it will place any child objects of the image tracker relative to the position of the detected image.
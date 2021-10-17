# FAQ and Troubleshooting

## Head Tracking isn't working

If the application does not appear to have head tracking, that is, the scene appears to move with your head, regardless of position or orientation, it may be because the Mixed Reality Toolkit configuration is incorrect.

Using the default configuration for the HoloLens 2 provided with the MRTK appears to cause this issue. Using the XRSDKConfiguration instead appears to resolve this issue.

Here is a related [blog post[(https://forum.unity.com/threads/mrtk-examples-moving-with-the-head.937364) that discusses a similar issue and provides the solution described above.

## The application doesn't seem to update when deployed

See [Unable to Deploy from Visual Studio](FAQ#unable-to-deploy-from-visual-studio)

## Unable to Deploy from Visual Studio

If deploying the application from visual studio is failing you can try renamingg the Package in Publishing section of the Player Settings menu in Unity.

This is a workaround for an issue that occurs when attempting to overwrite an existing package installed by another user. This can happen if one person deploys the application using their account, and another attempts to redeploy the application using another account.

To avoid this, always uninstall the deployed package before handing the HoloLens to another developer.

## The Surface meshes are not orientated correctly

Each GameObject needs to be active before it’s sent to the SurfaceObserver to have its mesh constructed. The GameObject that runs the script that communicates with the SurfaceObserver needs to be set to the origin otherwise the meshes can show up several meters away.

## Unable to Connect to the Web Server

If you are unable to connect to the Web Server from the client application there are a few things you can check.
1. The IP address in the client application is correct. This can be set in the Inspector window on the WebClient.cs script attached to the WebClient gameobject.
2. Check the port specified in the HoloLens interface application and client application are the same.

If these are both correct, then the Windows Defender firewall may be blocking the incoming connection. To solve this you can either,
1. Change the Network profile for your connection to Private on the HoloLens and Client devices.
2. Allow incoming connections to the HoloLens application through the Windows Defender firewall.

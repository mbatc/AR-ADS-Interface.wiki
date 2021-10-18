## About

This Project contains the User Interface to be displayed on the HoloLens. It contains two example scenes which implement two different User Interfaces. These interfaces can be controlled by a remote application using the [Gesture]() system.

> It is located in the [UnityProject](../blob/main/UnityProject) folder.

## Interfaces

The two sample interfaces serve as examples of what types of interfaces can be created using the tools provided, and how to do this.

> Each interface is implemented in a separate Unity scene. These can be found in [UnityProject/Assets/ADS-Simulator/Scenes](../blob/main/UnityProject/Assets/ADS-Simulator/Scenes)

### [TrafficLightInterface](../blob/main/UnityProject/Assets/ADS-Simulator/Scenes/TrafficLightInterface.scene)

This interface uses a basic [Toggle Gesture]() to enable and disable objects.

<p align="center">
  <img src="https://github.com/mbatc/AR-ADS-Interface/blob/main/Docs/img/traffic-light-interface.PNG" width="50%"/>
</p>

### [X-WingInterface](../blob/main/UnityProject/Assets/ADS-Simulator/Scenes/X-WingInterface.scene)

This interface uses a [Event Gesture]() to control Unity's animation systems. This is used to play various animations on the X-Wing based on the gesture inputs.

<p align="center">
  <img src="https://github.com/mbatc/AR-ADS-Interface/blob/main/Docs/img/x-wing-interface.PNG" width="50%"/>
</p>


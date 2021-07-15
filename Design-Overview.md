## Overview

This project is being developed to run on the HoloLens using Unity. It consists of a single server application and one or more clients applications. The server application runs on the HoloLens and exposes an interface to be used by one or more client applications to manipulate the AR environment.

<p align="center">
  <img src="https://github.com/mbatc/AR-ADS-Interface/blob/WikiAssets/Docs/img/Overview-System.png" width="50%"/>
</p>

### Gesture/Animation Library

TODO: Describe implementation and purpose

TODO: Add a page to the Wiki that contains all available gestures.

## HoloLens

### Web Server

The Web Server is made up of a collection of Web Services. Each Web Service can add custom behaviour to the server. This design makes the Web Server modular and flexible.

This diagram outlines the general structure of the Web Server component.

<p align="center">
  <img src="https://github.com/mbatc/AR-ADS-Interface/blob/WikiAssets/Docs/img/Overview-Web-Server.png" width="50%"/>
</p>

### Web Service

A Web Service is a component of the HoloLens server application. A service is able to receive and respond to messages sent over the network. This design allows for almost any kind of service to be implemented within the HoloLens application. For example, the Gesture library within the scene can be made accessible by implementing a service that can enumerate, activate, and deactivate these gestures.

In the Unity scene, a service is defined by creating a GameObject and attaching a script that derives from the [WebService](https://github.com/mbatc/AR-ADS-Interface/blob/main/UnityProject/Assets/ADS-Simulator/Scripts/Web/Core/WebService.cs) class. This GameObject can then be assigned to the WebServer's list of available services.

Below is a diagram of the structure of a WebService

<p align="center">
  <img src="https://github.com/mbatc/AR-ADS-Interface/blob/WikiAssets/Docs/img/Overview-Service-Template.png" width="50%"/>
</p>

When creating a new WebService component, you can implement the OnOpen, OnClose, OnMessage, and OnError functions to add behaviour for these events. See the [Add Object](https://github.com/mbatc/AR-ADS-Interface/blob/main/UnityProject/Assets/ADS-Simulator/Scripts/Web/Services/WebService_AddObject.cs) service for a simple example of this. These events are invoked on Unity's main thread, and so it is safe to manipulate the scene in the same way you would from any other C# script component.

### AR-Environment

This is the 3D scene of the HoloLens unity project. It contains the User Interface elements that can be displayed to the user. It also defines the gestures and animations that are accessible by client applications.

At this stage, gestures are defined by implementing the [IGesture](https://github.com/mbatc/AR-ADS-Interface/blob/UnityClientApplication/UnityProject/Assets/ADS-Simulator/Scripts/Gestures/IGesture.cs) interface and attaching them to a GameObject in the scene. This involves implementing an `Activate` and `Deactivate` function. These methods are called by the [Gesture Web Service](https://github.com/mbatc/AR-ADS-Interface/blob/UnityClientApplication/UnityProject/Assets/ADS-Simulator/Scripts/Web/Services/WebService_Gesture.cs) when a Client starts or stops a gesture. This approach allows any desired behaviour to be implemented in the Activate function through Unity's C# scripting API. A basic example of this can be seen in the [Blinker Gesture](https://github.com/mbatc/AR-ADS-Interface/blob/UnityClientApplication/UnityProject/Assets/ADS-Simulator/Scripts/Gestures/BlinkerGesture.cs) script.

The [Gesture Web Service](https://github.com/mbatc/AR-ADS-Interface/blob/UnityClientApplication/UnityProject/Assets/ADS-Simulator/Scripts/Web/Services/WebService_Gesture.cs) has a reference to a GameObject in the scene that represents the gesture list.

<p align="center">
  <img src="https://github.com/mbatc/AR-ADS-Interface/blob/WikiAssets/Docs/img/Overview-Gesture-WebService.PNG" width="50%"/>
</p>

Gestures can be added to the Web Service by adding children to this GameObject, that have a component which implements IGesture interface, as described earlier.

<p align="center">
  <img src="https://github.com/mbatc/AR-ADS-Interface/blob/WikiAssets/Docs/img/Overview-Gesture-List-Gameobject.PNG" width="50%"/>
</p>

## Client

### Client Application

The client application can be an external piece of software that communicates with the HoloLens via the Web Server to manipulate the AR Environment. For this project, we are developing a Unity application that uses the [Leap Motion Controller](https://www.ultraleap.com/product/leap-motion-controller/) to recognize hand gestures, and these gestures then send signals to the HoloLens to activate parts of the holographic User Interface.


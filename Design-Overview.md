## Overview

This project is being developed to run on the HoloLens using Unity. It consists of a single server application and one or more clients applications. The server application runs on the HoloLens and exposes an interface to be used by the clients to manipulate the AR environment.

<p align="center">
  <img src="https://github.com/mbatc/AR-ADS-Interface/blob/WikiAssets/Docs/img/Overview-System.png" width="50%"/>
</p>

### Gesture/Animation Library

## HoloLens

### Web Server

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

This is the 3D scene of the HoloLen unity project. It contains the User Interface elements that can be displayed to the user. It also defines the gestures and animations that are accessible by client applications.

## Client

### Client Application



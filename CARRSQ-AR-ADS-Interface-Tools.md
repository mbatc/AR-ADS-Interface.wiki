# Overview

This is a Unity Package containing tools for creating AR ADS Interfaces. These tools are used by the example projects in this repo.

Detailed below are the core components in this package.

# Interface

This folder contains scripts and prefabs that can be used to develop a User Interface for the HoloLens. It implements interface Gestures, Web Services, and Vuforia tracking. 

## Scripts

### Gestures

| File | Description |
| - | - |
| **Gestures**  |   |
| BlinkerGesture.cs | A toggle gesture that 'blinks' a gameobject, enabling/disabling it at the specified frequency. |
| EventGesture.cs | Invoke a Unity Event when a specific gesture command is received.  |
| GestureComponent.cs | The base class for gesture implementations |
| ScalarAnimationGesture.cs | Play an animation based on the received value. This value should be between 0 and 1. |
| ScalarEventGesture.cs | Invoke a Unity event, passing a the scalar value received as an argument. |
| ScalarGestureBase.cs | The base class used for implementing scalar gesture types. |
| ScalarTransformGesture.cs | Interpolate a GameObjects' transform between two other transforms based on the scalar value received. |
| ToggleGesture.cs | A simple gesture to toggle a GameObjects' visible state. |
| **Web**  |  |
| WebService_Gesture.cs |  |

### Web

| File | Description |
| - | - |
|   |   |


### Vuforia

| File | Description |
| - | - |
|   |   |
| - | - |
|  |  |


## Prefabs

# Client

This folder contains scripts and prefabs that can be used to create a remote client application to send commands to the HoloLens interface.

## Scripts

| File | Description |
| - | - |
|   |   |

## Prefabs

| File | Description |
| - | - |
|   |   |

# Shared

This folder contains the common scripts and assets that are shared between both the Interface, and Client implementations.

## Scripts

| File | Description |
| - | - |
| JSONUtil.cs | Provides a simple interface for parsing and manipulating the JSON format used by the Web Server. This should be used to parse messages if you intend to create a custom web service. |
| WebClient.cs | The Client implementation for the Web Server. A client is simply a collection of WebClientServices. It will connect to the an address and attempt to open a connection with the services specified. |
| WebClientService.cs | Defines a client applications behaviour when connected to a specific service. The [WebClientService_Gestures.cs](../blob/main/Common/Client/Scripts/Web/WebClientService_Gestures.cs) script is implemented using this. |
| WebServer.cs | The Server side implementation of the HoloLens Web Server. It is a collection of WebServices, and is hosted on the port specified. A client can then connect, and send messages to any of the listed Web Services. |
| WebService.cs | Implements a service to be hosted by a server application. The [WebService_Gesture.cs](../blob/main//Common/Interface/Script/Web/WebService_Gesture.cs) script is implemented using this. |

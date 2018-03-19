The dashboard is the page where you will find all the information of the system:

## Software version
The software version of each element of the system, so that you can now if your system is up-to-date. By clicking on the ["Check updates" button](https://vrtracker.xyz/documentation), you will be redirected to our website on a specific page describing how which are the latest version and what are the latest features added.
![dashboard updates](images/softwareUpdates.png "Dashboard updates description")

## General Information
You will be able to see if have successfully connected to the Gateway. It will display a green bar when connected.
![connected to gateway](images/ConnectedToGateway.png "Connection success")
If the connection has failed, you will be able to click on *help*, to be redirect to our FAQ
![disconnected to gateway](images/DisconnectedToGateway.png "Connection failed")

You have also the information on how many devices you have currently connected to the gateway
![number of devices](images/GeneralInfo.png "Number of devices")


## The Different network elements
You should be able to see all the devices connected to the system, the different cameras, the tags, and the users
On each part, you can see more details of each component.

### Cameras
You will see all the different cameras connected to the gateway, and more details information on each camera. 
![Camera Info](images/Cameras.png "Camera Information")

On each camera, you will find the follow information:
* The *MAC address* of the device
* The *IP address* of the device
* The current *software version*
* The *calibration state*, *true* means it's calibrated, and *false* that is need to be calibrated
* The *activation state*, *true* means it's activated and the information provided to the gateway will be taken into account, and *false* the gateway won't take into account its data. You can use this state, to discard a camera that seems to be badly calibrated.
* The *position*, it will help you identify where this camera is. 

When you click on a camera, you will see the corresponding case turning yellow. 
The camera should also display a yellow light, if it's not currently tracking a tag. **The red light** on the camera means that it is currently tracking something. If you have no tag turned on, it means that your cameras are currently seeing interferences.
![Selected Camera](images/SelectedCamera.png "Selected Camera")

When the camera is selected, you should see the **Camera Settings* displayed as below
![Camera Settings](images/CameraSettings.png "Camera Settings")


* You can set the limit of the user area, by simply updating the value in the bottom of this page and save it. It will automatically resize the boundaries in the Unity Plugin
* You need also to calibrate the new version of the Tags, check the follow link to see how to [calibrate them](https://vrtracker.xyz/tag-calibration/)
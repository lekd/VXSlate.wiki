# To run the VXSlate system, please make sure that you have the following source codes.
* VXSlate ([project link](https://github.com/lekd/VXSlate)): an VR demo application where a user will see that he/she is interacting with a virtual large display.
* MultiTouchHandler ([project link](https://github.com/lekd/MultiTouchHandler)): an Android application that captures touch interactions on a device's screen and sends them to VXSlate
* NodeJSSimpleServer([project link](https://github.com/lekd/NodeJSSimpleServer)): a websocket server responsible for forwarding touch interaction data from MultiTouchHandler to VXSlate

# To run the system, please follow these steps:

* Download NodeJS, navigate to the folder of NodeJSSimpleServer and type "node app.js" to run the server. By default, the server will be listening to port 8080. Try to grab the IP address of the computer running the server code.
* After deploying MultiTouchHandler on an Android device, run it. The application will ask the users to provide the server address. Please type in the address as follow: \<server IP\>:8080
* If the user is running VXSlate on Window, please open Assets/Resources/VXSlateServerAddress.txt and change the address as the one above (\<server IP\>:8080). If the user is running VXSlate on an Android device, please navigate to /sdcard/Android/data/com.Screenroom/files/, create a file VXSlateServerAddress.txt and put the server address (\<server IP\>:8080) in the file. Now you are ready to run VXSlate.

# Format of touch interaction data
When a touch event happens on MultiTouchHandler, the data will be sent VXSlate via the server as JSON data with the following structure:\
{<br/>
&nbsp;&nbsp;&nbsp;EventType: \<value\> (0: touch down, 1: touch move, 2: touch up/cancelled)\
&nbsp;&nbsp;&nbsp;PointerCount: \<value\> (number of fingers touching the screen)\
&nbsp;&nbsp;&nbsp;AvaiPointers: (followed by arrays of data of fingers on the screen)\
&nbsp;&nbsp;&nbsp;[<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//data of finger 1\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ID:\<value\> (ID of finger 1)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RelX:\<value\> (X position of the finger, normalized to the mobile device's screen width)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RelY:\<value\> (Y position of the finger, normalized to the mobile device's screen height)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RelVelX:\<value\> (X velocity (per second) of the finger, normalized to the mobile device's screen width)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RelVelY:\<value\> (Y velocity (per second) of the finger, normalized to the mobile device's screen height)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//data of finger 2\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ID:\<value\> (ID of finger 2)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RelX:\<value\> (X position of the finger, normalized to the mobile device's screen width)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RelY:\<value\> (Y position of the finger, normalized to the mobile device's screen height)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RelVelX:\<value\> (X velocity (per second) of the finger, normalized to the mobile device's screen width)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RelVelY:\<value\> (Y velocity (per second) of the finger, normalized to the mobile device's screen height)\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}\
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;......\
&nbsp;&nbsp;&nbsp;]<br/>
}<br/>

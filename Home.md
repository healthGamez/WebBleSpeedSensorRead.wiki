# Background 
In [previous project](https://github.com/healthGamez/firstBikeGame/wiki/stationary-bike-game) a stationary bike exercise game was made. In that project, to read the speed of bike, and Seeduino microprocessor/IO card was used that was soldered to existing magnetic reed-switch of the original bike speed-meter. 

That approach to reading the speed has some disadvantages:
1. First and primary disadvantage is that it requires skill and tools that are not available to most potential targets of the exercise game, i.e. the skills and tools need to solder electronics. 
2. Second, the connection is wired, using USB-serial interface, which is less convenient than a wireless setup, especially as bike has moving parts. 

Thus my next aim, with Hashem's help, is to replace the use of the Seeduino card with an off-the-shelf Bluetooth speed-sensor. 

# Hardware 
The hardware chosen for this project is a [Magene S3+ Speed/Cadence Dual Mode Sensor](https://magenefitness.com/product_s3.html). However as it is based on the BLE (Bluetooth Low Energy) [GATT (Generic Attribute Profile)](https://www.bluetooth.com/bluetooth-resources/intro-to-bluetooth-gap-gatt/) standard, any  BLE GATT Bicycle Speed/Cadence Sensor may be used in same way. 

# Software 
The first thought was to use Windows Bluetooth API to connect the sensor to unity game, however during research I found that is might be both easier and preferable to use the [Web-Bluetooth API](https://web.dev/bluetooth/)  that will allow for making a web-based (webGl) game. 

The setup planned is pairing to BLE sensor and reading sensor data through java-script and the [Web-Bluetooth API](https://web.dev/bluetooth/) and to send the data through Unity API message to the unity-program.

## Web page, html java-script
### html
First step is to create a simple html page with 3 buttons; connect, start and stop. 
```html
<!DOCTYPE html>
<html>
<head>
    <title>Page Title</title>
</head>
<body>
    <h1>Web BLE Speed-Sensor Read</h1>
    <button id="Connect">Connect with BLE device</button>
    <button id="Start" disabled>Start</button>
    <button id="Stop" disabled>Stop</button>

</body>
</html>
```
After this we add a external java-script to the web-page: 
```html
<!DOCTYPE html>
<html>
<head>
    <title>Page Title</title>
</head>
<body>
    <h1>Web BLE Speed-Sensor Read</h1>
    <button id="Connect">Connect with BLE device</button>
    <button id="Start" disabled>Start</button>
    <button id="Stop" disabled>Stop</button>
    <script src="BleConnection.js"></script>

</body>
</html>
```
### Java-script, checking if browser support Bluetooth API 
Next step is to create a java-script function the check if the browser support the web-Bluetooth API. And event-listener is added that will call the function when the connect-button is pressed. 

```js
document.querySelector('#Connect').addEventListener('click', function () {
    if (isWebBluetoothEnabled()) { connect() }
})


function isWebBluetoothEnabled() {
    if (!navigator.bluetooth) {
        console.log('Web Bluetooth API is not available in this browser!')
        return false
    }
    return true
}

function connect() {
    console.log('Web Bluetooth API is available in this browser!')
 }
```
Now if we open the html page in Chrome (which support Bluetooth API) and press connect, we'll get in the console (opened with F12 key), the message 'Web Bluetooth API is available in this browser!', however if we try the same in Internet Explorer we get the message 'Web Bluetooth API is not available in this browser!'

### Finding and connecting to sensor
Third step is to find and connect to a Bicycle Speed/Cadence Sensor. The API function used to find and pair to BLE sensor is `navigator.bluetooth.requestDevice([options])`, where option indicate which sensors we are looking for. In this case we want Bicycle Speed/Cadence Sensor. The GATT servive for  Bicycle Speed/Cadence Sensor is 	[Cycling Speed and Cadence Service ](https://www.bluetooth.com/specifications/specs/cycling-speed-and-cadence-service-1-0/), code-name 'cycling_speed_and_cadence'. 
To structure the code we add a function for detecting sensor called getDeviceInfo().
Thus the code to find out sensor will be:

```js
var bleService = 'cycling_speed_and_cadence'//GATT service requied in sensor 
var bluetoothDeviceDetected
var gattServer

document.querySelector('#Connect').addEventListener('click', function () {
    if (isWebBluetoothEnabled()) { connect() }
})

//function to check if browser support web-BLT API
function isWebBluetoothEnabled() {
    if (!navigator.bluetooth) {
        console.log('Web Bluetooth API is not available in this browser!')
        return false
    }
    return true
}

//Function to find and connect to BLE sensor supporting specified GATT service
function getDeviceInfo() {
    let options = {
        filters: [{ services: [bleService] }]
    }

    console.log('Requesting cycling speed and cadence Bluetooth Device...')
    return navigator.bluetooth.requestDevice(options).then(device => {
        bluetoothDeviceDetected = device
        console.log('device detected: ' + bluetoothDeviceDetected.name)
    }).catch(error => {
        console.log('Argh! ' + error)
    })
}

//Run when pressing connect button
function connect() {
    console.log('Web Bluetooth API is available in this browser!')
function connect() {
    console.log('Web Bluetooth API is available in this browser!')
    getDeviceInfo().then(_ => {
            return bluetoothDeviceDetected.gatt.connect()
        })
        .then(server => {
                gattServer = server
                console.log('Connected to Gatt-server')           
        })
        }).catch(error => {
            console.log('Argh! ' + error)
        })
    
 }
```
With above, pressing connect-open open up a popup window with a list of all sensors available the support the GATT Cycling Speed and Cadence Service. Selecting a sensor in the list and clicking pair will connect the sensor and sensor name will be logged in console. 

### Reading value from sensor 
Having connected to sensor it's time to read data from the sensor. Data-points in GATT are called _Characteristics _. Each characteristics has one or more _properties_ which defines how to interact with the data. 
* Property _read_ means we can read data from point. (client pull) 
* Property _write_ means we can write to point. 
* Property _notify_ means we can subscribe to data-point and get notified by sensor whenever value changes (server push). 
* Property _indicate_ means us similar to notify but requires confirmation from client (computer/phone etc.) that data server (sensor) sent has been received.  

The characteristics available in Cycling Speed and Cadence Service is given in bellow table from specification document.
![service characteristics table](https://user-images.githubusercontent.com/2247737/108084433-d95df080-707c-11eb-89d4-723f63307caa.jpeg)

The data we want is the _CSC Measurement_ which contains the rotation speed, which is what interests us. As can be seen, this characteristic do not support property _notify_ (but not _read_), thus we need to subscribe to it (, if we try to read it (pull) we'll get an error).

First we need to get the desired characteristic, we do this immediately after connecting to Gatt-server established. 
Getting the characteristic-object is done it two stages, first step (`gattServer.getPrimaryService(bleService)`) gets the _service_, the second stage (`service.getCharacteristic(bleCharacteristic)`) gets the _characteristic_. 

Thus we add variable for destired characteristic and for storing the characteristic object. 
```.js 
var bleCharacteristic = 'csc_measurement'

var gattCharacteristic
```
And we modify the connect function 
```.js 
function connect() {
    console.log('Web Bluetooth API is available in this browser!')
    getDeviceInfo().then(_ => {
            return bluetoothDeviceDetected.gatt.connect()
        })
        .then(server => {
                gattServer = server
                console.log('Connected to Gatt-server')           
        })
        .then(_ => {
            console.log('Getting GATT Service...')
            console.log(gattServer)
            return gattServer.getPrimaryService(bleService)
        })
        .then(service => {
             console.log('Getting GATT Characteristic...')
               return service.getCharacteristic(bleCharacteristic)
        })
        .then(characteristic => {
            gattCharacteristic = characteristic
          

        })
        .catch(error => {
            console.log('Argh! ' + error)
        })
    
 }
```
After this we add subscription that is started when _Start_-button is pressed and stopped when _Stop_-button is pressed 
We add event handler for start and stop butttons. 

```.js 
    document.querySelector('#start').addEventListener('click', function (event) {
        if (isWebBluetoothEnabled()) { start() }
    })

    document.querySelector('#stop').addEventListener('click', function (event) {
        if (isWebBluetoothEnabled()) { stop() }
    })
```
When pressing start button we start notification. 
```.js
function start() {
    console.log('Start reading...')
    gattCharacteristic.startNotifications()
        .then(gattCharacteristic.addEventListener('characteristicvaluechanged', handleCharacteristicValueChanged)))
      .catch (error => {
        console.log('Argh! ' + error)
    })
    
    document.querySelector('#Start').disabled = true
    document.querySelector('#Stop').disabled = false
}
```
When pressing stop button we stop notification. 
```.js
function stop() {
    gattCharacteristic.stopNotifications()
        .then(_ => {
            console.log('Stop reading...')
            document.querySelector('#Start').disabled = false
            document.querySelector('#Stop').disabled = true
        })
        .catch(error => {
            console.log('[ERROR] Stop: ' + error)
        })
}
```
When notification is revived, 'function handleCharacteristicValueChanged(event)` is called. 
```.js
function handleCharacteristicValueChanged(event) {
    const value = event.target.value;
    let a = [];
    // Convert raw data bytes to hex values just for the sake of showing something.
    for (let i = 0; i < value.byteLength; i++) {
        a.push('0x' + ('00' + value.getUint8(i).toString(16)).slice(-2));
    }
    console.log('> ' + a.join(' '));
}
```
Now running this in Chrome, pairing to sensor and pressing will give us continuous notifications from the sensor, example:
```
> 0x02 0xf0 0xb7 0x67 0x2b
> 0x02 0xf1 0xb7 0x16 0x31
> 0x02 0xf2 0xb7 0x6d 0x36
> 0x02 0xf3 0xb7 0xac 0x3a
> 0x02 0xf4 0xb7 0x51 0x3e
> 0x02 0xf5 0xb7 0xf7 0x41
> 0x02 0xf6 0xb7 0x9d 0x45
> 0x02 0xf7 0xb7 0x11 0x49

```
### Parsing sensor reading 
Next step is to parse the data received.

The  _CSC Measurement_  data consists of a _flag field_ followed by fields that give _cumulative wheel/crank rotation_ and _time-stamp_ for last wheel/crank event.

Bit 0 of flag field indicates if sensor contains wheel rotation measurement, bit 1 of  flag field indicates if sensor contains crank rotation measurement, this let us know what data the following fields contain, if they contain wheel or crank rotation data, or both. 

The Cumulative Wheel Revolutions value, which represents the number of times a wheel rotates, is used in combination with the Last Wheel Event Time and the wheel circumference stored on the Client to determine 1) the speed of the bicycle and 2) the distance traveled. In addition, if there is link loss, the Cumulative Wheel Revolutions value can be used to calculate the average speed of the bicycle during the link loss. 

The Cumulative Crank Revolutions value, which represents the number of times a crank rotates, is used in combination with the Last Crank Event Time to determine 1) if the cyclist is coasting and 2) the average cadence. Average cadence is not accurate unless 0 cadence events (i.e. coasting) are subtracted. In addition, if there is link loss, the Cumulative Crank Revolutions value can be used to calculate the average cadence during the link loss.

The ‘event time’ is a free-running-count of 1/1024 second units and it represents the time when the revolution was detected by the wheel/crank rotation sensor. Since several revolution events can occur between transmissions, only the Last Event Time value is transmitted.

>  In above example output, flag field value is '0x02', i.e. '0b00000010', meaning bit 0 value is 0 while bit 1 value is 1, thus the sensor is identified as containing only  crank-rotation data. 

>  Cumulative Crank Revolutions value increase in example from 0xb700 to 0xb707, i.e. 7 revolutions. Time stamp value increase from  0x2b67 to 0x4911. As the value is 1/1024 seconds, the time passed is  (18,705-11,111)/1024=7 seconds. Thus the average crank speed in example is 1 round per seconds, i.e. 60 rpm. 

This is the function for parsing the data:
```.js
function parseCscValue(value) {
    value = value.buffer ? value : new DataView(value);    // In Chrome 50+, a DataView is returned instead of an ArrayBuffer.
    const flagField = value.getUint8(0)
    let result = {}
    result.flagField = flagField
    let index =1

    switch (flagField) {
        case 1: //Sensor is Wheel revolution sensor
            result.cumulativeWheelRevolutions = value.getUint32(index, /*littleEndian=*/true)
            index += 4
            result.wheelTimeStamp = value.getUint16(index, /*littleEndian=*/true)
            break

        case 2: //Sensor is Crank revolution sensor
            result.cumulativeCrankRevolutions = value.getUint16(index, /*littleEndian=*/true)
            index += 2
            result.crankTimeStamp = value.getUint16(index, /*littleEndian=*/true)
            break

        case 3: //Sensor is Wheel and Crank revolution sensor
            result.cumulativeWheelRevolutions = value.getUint32(index, /*littleEndian=*/true)
            index += 4
            result.wheelTimeStamp = value.getUint16(index, /*littleEndian=*/true)

            result.cumulativeCrankRevolutions = value.getUint16(index, /*littleEndian=*/true)
            index += 2
            result.crankTimeStamp = value.getUint16(index, /*littleEndian=*/true)
            break

        default: //This should never happen
            console.log("error, undefined flagfield value:" + flagField)
    }
    return result
}
```
First the flag field is parsed, then depending on the type of sensor (as given by flag field) the cumulative revolutions and time-stamp is parsed.
We send the parsed data to console. 

The complete code (so far) is thus:
```.js

var bleService = 'cycling_speed_and_cadence'//GATT service requied in sensor 
var bleCharacteristic = 'csc_measurement' //GATT characteristic desrited
var bluetoothDeviceDetected //Device object
var gattServer //GATT server object
var gattCharacteristic //GATT characteristic object

document.querySelector('#Connect').addEventListener('click', function () {
    if (isWebBluetoothEnabled()) { connect() }
})

document.querySelector('#Start').addEventListener('click', function (event) {
    if (isWebBluetoothEnabled()) { start() }
})

document.querySelector('#Stop').addEventListener('click', function (event) {
    if (isWebBluetoothEnabled()) { stop() }
})



//function to check if browser support web-BLT API
function isWebBluetoothEnabled() {
    if (!navigator.bluetooth) {
        console.log('Web Bluetooth API is not available in this browser!')
        return false
    }
    return true
}

//Function to find and connect to BLE sensor supporting specified GATT service
function getDeviceInfo() {
    let options = {
        filters: [{ services: [bleService] }]
    }

    console.log('Requesting cycling speed and cadence Bluetooth Device...')
    return navigator.bluetooth.requestDevice(options).then(device => {
        bluetoothDeviceDetected = device
        console.log('device detected: ' + bluetoothDeviceDetected.name)
    }).catch(error => {
        console.log('Argh! ' + error)
    })
}

//Run when pressing connect button
function connect() {
    console.log('Web Bluetooth API is available in this browser!')
    getDeviceInfo().then(_ => {
            return bluetoothDeviceDetected.gatt.connect()
        })
        .then(server => {
                gattServer = server
                console.log('Connected to Gatt-server')           
        })
        .then(_ => {
            console.log('Getting GATT Service...')
            console.log(gattServer)
            return gattServer.getPrimaryService(bleService)
        })
        .then(service => {
             console.log('Getting GATT Characteristic...')
               return service.getCharacteristic(bleCharacteristic)
        })
        .then(characteristic => {
            gattCharacteristic = characteristic
            document.querySelector('#Start').disabled = false
            document.querySelector('#Stop').disabled = true
        })
        .catch(error => {
            console.log('Argh! ' + error)
        })
    
}

//When pressing start, start notification of bike speed measurment
function start() {
    gattCharacteristic.startNotifications()
        .then(_ => {
            gattCharacteristic.addEventListener('characteristicvaluechanged', handleCharacteristicValueChanged)
            console.log('Start reading...')
            document.querySelector('#Start').disabled = true
            document.querySelector('#Stop').disabled = false
      })
      .catch (error => {
        console.log('Argh! ' + error)
       })
    }

//When pressing stop, stop notification of bike speed measurment
function stop() {
    gattCharacteristic.stopNotifications()
        .then(_ => {
            console.log('Stop reading...')
            document.querySelector('#Start').disabled = false
            document.querySelector('#Stop').disabled = true
        })
        .catch(error => {
            console.log('[ERROR] Stop: ' + error)
        })
}

//Called when notification recived from sensor
function handleCharacteristicValueChanged(event) {
    const value = event.target.value;
    let a = [];
    // Convert raw data bytes to hex values just for the sake of showing something.
    for (let i = 0; i < value.byteLength; i++) {
        a.push('0x' + ('00' + value.getUint8(i).toString(16)).slice(-2));
    }
    console.log('> ' + a.join(' '));

    const parsedCscValue = parseCscValue(value)
    console.log(parsedCscValue)
}

//Parsing function for CSC value
function parseCscValue(value) {
    value = value.buffer ? value : new DataView(value);    // In Chrome 50+, a DataView is returned instead of an ArrayBuffer.
    const flagField = value.getUint8(0)
    let result = {}
    result.flagField = flagField
    let index =1

    switch (flagField) {
        case 1: //Sensor is Wheel revolution sensor
            result.cumulativeWheelRevolutions = value.getUint32(index, /*littleEndian=*/true)
            index += 4
            result.wheelTimeStamp = value.getUint16(index, /*littleEndian=*/true)
            break

        case 2: //Sensor is Crank revolution sensor
            result.cumulativeCrankRevolutions = value.getUint16(index, /*littleEndian=*/true)
            index += 2
            result.crankTimeStamp = value.getUint16(index, /*littleEndian=*/true)
            break

        case 3: //Sensor is Wheel and Crank revolution sensor
            result.cumulativeWheelRevolutions = value.getUint32(index, /*littleEndian=*/true)
            index += 4
            result.wheelTimeStamp = value.getUint16(index, /*littleEndian=*/true)

            result.cumulativeCrankRevolutions = value.getUint16(index, /*littleEndian=*/true)
            index += 2
            result.crankTimeStamp = value.getUint16(index, /*littleEndian=*/true)
            break

        default: //This should never happen
            console.log("error, undefined flagfield value:" + flagField)
    }
    return result
}

      result.crankTimeStamp = value.getUint16(index, /*littleEndian=*/true)
            break

        default: //This should never happen
            console.log("error, undefined flagfield value:" + flagField)
    }
    return result
}

```
The above phase 1 example is available live on [https://healthgamez.github.io/WebBleSpeedSensorReadPhase1/index.html](https://healthgamez.github.io/WebBleSpeedSensorReadPhase1/index.html) 

## Unity App
Phase 2 of this is to create a Unity app that will get the speed values from the Java-script. In real implementation, the will be a game, but here in this example we'll just receive and display the speed. 

Fist of we'll create a new 2D Unity project (located in /Web-BLE Example Unity App directory of repository) . 

After that we add a canvas and it 6 text objects for labels and values and  a _JavascriptHook_ empty object and add to it script JavascriptHook.cs  :
![Screenshot 2021-02-24 165648](https://user-images.githubusercontent.com/2247737/109019064-51519980-76c1-11eb-819e-ff6d610aba3f.jpg)
To access the value filed they are named. 

In script we first of all declare text-object and link them the the text objects in canvas. 
```.cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class JavascriptHook : MonoBehaviour
{
    private Text cumulativeRoundsValueText;
    private Text lastTimeStampValueText;
    private Text speedValueText;

    private void Start()
    {
        cumulativeRoundsValueText = GameObject.Find("CumulativeRoundsValue").GetComponent<UnityEngine.UI.Text>();
        lastTimeStampValueText= GameObject.Find("LastTimeStampValue").GetComponent<UnityEngine.UI.Text>();
        lastTimeStampValueText = GameObject.Find("LastTimeStampValue").GetComponent<UnityEngine.UI.Text>();
        speedValueText = GameObject.Find("SpeedValue").GetComponent<UnityEngine.UI.Text>();
    }

    private void Update()
    {
        
    }
}
```
Now we want to get values from the java-script we made above into the unity app. 

The method for doing this is 'unityInstance.SendMessage(objectName, methodName, value)'.* 
Example:
```.js
unityInstance.SendMessage('MyGameObject', 'MyFunction');
unityInstance.SendMessage('MyGameObject', 'MyFunction', 5);

unityInstance.SendMessage('MyGameObject', 'MyFunction', 'MyString');
``` 
Using this method in JavaScript will call method _MyFunction_ in game-object  _MyGameObject_ and optionally pass a value or string to it. 

In our case we want to pass the cumulative rounds and and last time-stamp, we can do this calling multiple methods and pass multiple values or passing a Json formatted string, I'll use the later. 

Thus we need to add in our JavasriptHook a method that will receive a Json sting and will extract from it the values. 

First we add a class that parallels the data-object we created in the Java-script:
```.js
 public class SensorReadingJsonObject
    {
        public byte flagField;
        public uint cumulativeWheelRevolutions;
        public ushort wheelTimeStamp;
        public ushort cumulativeCrankRevolutions;
        public ushort crankTimeStamp;
    }
```
Then we make a method that get the json, and updates the text-fileds:
```.js
    public void getSensorReading(string readingJson) {
        SensorReadingJsonObject sensorReadingJsonObject = JsonUtility.FromJson<SensorReadingJsonObject>(readingJson);
        switch (sensorReadingJsonObject.flagField)
        {
            case 1:
                cumulativeRoundsValueText.text = sensorReadingJsonObject.cumulativeWheelRevolutions.ToString()+" rounds";
                lastTimeStampValueText.text = sensorReadingJsonObject.wheelTimeStamp.ToString();
                break;
            case 2:
                cumulativeRoundsValueText.text = sensorReadingJsonObject.cumulativeCrankRevolutions.ToString() + " rounds";
                lastTimeStampValueText.text = sensorReadingJsonObject.crankTimeStamp.ToString();
                break;
            case 3:
                cumulativeRoundsValueText.text = sensorReadingJsonObject.cumulativeWheelRevolutions.ToString() + " rounds / " 
                    + sensorReadingJsonObject.cumulativeCrankRevolutions.ToString() + " rounds"; 
                lastTimeStampValueText.text = sensorReadingJsonObject.wheelTimeStamp.ToString()
                    +" / "+ sensorReadingJsonObject.crankTimeStamp.ToString();
                break;
            default:
                Debug.LogError("Unexpected json parsing error");
                break;
            
        }
    }
``` 
(The complete class is found in the repository. )

In BleConnection.js we add to event handling function a call to out unit function by calling method 
'unityInstance.SendMessage('JavascriptHook', 'getSensorReading', JSON.stringify(parsedCscValue));'

```.js

//Called when notification recived from sensor
function handleCharacteristicValueChanged(event) {
    const value = event.target.value;
    let a = [];
    // Convert raw data bytes to hex values just for the sake of showing something.
    for (let i = 0; i < value.byteLength; i++) {
        a.push('0x' + ('00' + value.getUint8(i).toString(16)).slice(-2));
    }
    console.log('> ' + a.join(' '));

    const parsedCscValue = parseCscValue(value)
    console.log(parsedCscValue)
    unityInstance.SendMessage('JavascriptHook', 'getSensorReading', JSON.stringify(parsedCscValue));
}

```

After this we go to File->Build-settings, select target to WebGL, hit build and run and (create and) select and build output directory. 
When built completed we should see something like the bellow:
![Screenshot 2021-02-25 143001](https://user-images.githubusercontent.com/2247737/109153770-02b20700-7776-11eb-939b-505558cda312.jpg)

This is our WebGL app, embeded in the standard template index.html. In order to use what we created above, we need to combine this with what we did above. One way to do so is to copy the  BleConnection.js to out build output directory and the index.html file to combine it with out pervious index.html file, the resulting html file is: 
```.html
<!DOCTYPE html>
<html lang="en-us">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
    <title>Unity WebGL Player | Web-BLE Example Unity App</title>
    <link rel="shortcut icon" href="TemplateData/favicon.ico">
    <link rel="stylesheet" href="TemplateData/style.css">
    <script src="TemplateData/UnityProgress.js"></script>
    <script src="Build/UnityLoader.js"></script>
    <script>
      var unityInstance = UnityLoader.instantiate("unityContainer", "Build/Build.json", {onProgress: UnityProgress});
    </script>
  </head>
  <body>
     <h1>Web BLE Speed-Sensor Read</h1>
    <button id="Connect">Connect with BLE device</button>
    <button id="Start" disabled>Start</button>
    <button id="Stop" disabled>Stop</button>
    <script src="BleConnection.js"></script>
	
	<div class="webgl-content">
      <div id="unityContainer" style="width: 960px; height: 600px"></div>
      
    </div>
  </body>
</html>

```
Now when reloading page it should look like this:
![Screenshot 2021-02-25 144308](https://user-images.githubusercontent.com/2247737/109155084-d303fe80-7777-11eb-834d-abbba487db7e.jpg)
Here we have both the WebGL app, and the buttons to connect to BLE sensor, now hit connect, pair to sensor, click start and we should see our sensor reading-showing up in the app.

After this we add speed calculation to the the C# code, the complete code is: 
```.cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class JavascriptHook : MonoBehaviour
{
    private Text cumulativeRoundsValueText;
    private Text lastTimeStampValueText;
    private Text speedValueText;
    
    private uint previousCumulativeWheelRevolutions;
    private ushort previousWheelTimeStamp;
    private ushort previousCumulativeCrankRevolutions;
    private ushort previousCrankTimeStamp;
    private float lastupdate;

    private float maxRoundTime = 3.0F;

    private void Start()
    {
        cumulativeRoundsValueText = GameObject.Find("CumulativeRoundsValue").GetComponent<UnityEngine.UI.Text>();
        lastTimeStampValueText= GameObject.Find("LastTimeStampValue").GetComponent<UnityEngine.UI.Text>();
        lastTimeStampValueText = GameObject.Find("LastTimeStampValue").GetComponent<UnityEngine.UI.Text>();
        speedValueText = GameObject.Find("SpeedValue").GetComponent<UnityEngine.UI.Text>();
    }

    private void Update()
    {
        
    }

    public void getSensorReading(string readingJson) {
        SensorReadingJsonObject sensorReadingJsonObject = JsonUtility.FromJson<SensorReadingJsonObject>(readingJson);
        switch (sensorReadingJsonObject.flagField)
        {
            case 1:
                cumulativeRoundsValueText.text = sensorReadingJsonObject.cumulativeWheelRevolutions.ToString()+" rounds";
                lastTimeStampValueText.text = sensorReadingJsonObject.wheelTimeStamp.ToString();
                if (previousCumulativeWheelRevolutions!=0 && previousCumulativeWheelRevolutions!=sensorReadingJsonObject.cumulativeWheelRevolutions){
                    double WheelRoundsSinceLast=sensorReadingJsonObject.cumulativeWheelRevolutions-previousCumulativeWheelRevolutions;
                    double timeSinceLastRound = (sensorReadingJsonObject.wheelTimeStamp - previousWheelTimeStamp)/1024.0;
                    double timeSinceLastRound2 = (Time.fixedTime - lastupdate);

                    if (timeSinceLastRound>0.0 && timeSinceLastRound <= maxRoundTime){
                        speedValueText.text=(WheelRoundsSinceLast/timeSinceLastRound*60.0).ToString("0.00")+"/"+(WheelRoundsSinceLast / timeSinceLastRound2 * 60.0).ToString("0.00") + " rpm";
                        lastupdate=Time.fixedTime;
                    }
                }
                else if ((Time.fixedTime-lastupdate)>maxRoundTime){
                    speedValueText.text="0.0 rpm";
                }
  
                if (previousCumulativeWheelRevolutions!=sensorReadingJsonObject.cumulativeWheelRevolutions){
                    previousCumulativeWheelRevolutions=sensorReadingJsonObject.cumulativeWheelRevolutions;
                    previousWheelTimeStamp=sensorReadingJsonObject.wheelTimeStamp;
                }
              
                break;
            case 2:
                cumulativeRoundsValueText.text = sensorReadingJsonObject.cumulativeCrankRevolutions.ToString() + " rounds";
                lastTimeStampValueText.text = sensorReadingJsonObject.crankTimeStamp.ToString();
                
                if (previousCumulativeCrankRevolutions != 0 && previousCumulativeCrankRevolutions!=sensorReadingJsonObject.cumulativeCrankRevolutions){
                    double CrankRoundsSinceLast=sensorReadingJsonObject.cumulativeCrankRevolutions-previousCumulativeCrankRevolutions;
                    double timeSinceLastRound = (sensorReadingJsonObject.crankTimeStamp - previousCrankTimeStamp) / 1024.0;
                    double timeSinceLastRound2 = (Time.fixedTime - lastupdate);


                    if (timeSinceLastRound>0.0 && timeSinceLastRound2 <= maxRoundTime)
                    {
                        speedValueText.text=(CrankRoundsSinceLast/timeSinceLastRound*60.0).ToString("0.00")+"/"+ (CrankRoundsSinceLast / timeSinceLastRound2 * 60.0).ToString("0.00") + " rpm";
                        
                    }
                    lastupdate = Time.fixedTime;
                }
                else if ((Time.fixedTime-lastupdate)> maxRoundTime)
                {
                    speedValueText.text="0.0 rpm";
                }

                if (previousCumulativeCrankRevolutions!=sensorReadingJsonObject.cumulativeCrankRevolutions){
                    previousCumulativeCrankRevolutions=sensorReadingJsonObject.cumulativeCrankRevolutions;
                    previousCrankTimeStamp=sensorReadingJsonObject.crankTimeStamp;
                }
                break;
            case 3:
                cumulativeRoundsValueText.text = sensorReadingJsonObject.cumulativeWheelRevolutions.ToString() + " rounds / " 
                    + sensorReadingJsonObject.cumulativeCrankRevolutions.ToString() + " rounds"; 
                lastTimeStampValueText.text = sensorReadingJsonObject.wheelTimeStamp.ToString()
                    +" / "+ sensorReadingJsonObject.crankTimeStamp.ToString();
                
                //TODO implement for dual sensor
                
                break;
            default:
                Debug.LogError("Unexpected json parsing error");
                break;
            
        }
    }

    public class SensorReadingJsonObject
    {
        public byte flagField;
        public uint cumulativeWheelRevolutions;
        public ushort wheelTimeStamp;
        public ushort cumulativeCrankRevolutions;
        public ushort crankTimeStamp;
    }
}
```
Note that there a two calculated speeds, the first use the time-stamp from sensor (as per design), the second internal time-stamp in Unity. I did this because I found out while trying that the sensor is using some kind of "smoothing" algorithm when time-stamping, so it is not giving the actual time-stamps of the rounds but a "smoothened" time-stamp, this causes the reading to have slowed response when changing rotation speed, something that is not always desired, and even if I desire it, I prefer to be able to control the smoothing. 

Before building, note that building will replace the edited index.html file with standard file, so either save it and restore it after build, or make a [custom WebGL template ](https://docs.unity3d.com/Manual/webgl-templates.html) with the edited index.html file and .js file.

##Calling JavaScript from Unity - 100 % Unity UI. 
In above example we call Unity methods from web-page JavaScript, and our UI for pairing with the sensor is in the web-page. 
Unity also has a method to call webpage JavaScript methods from unit, allowing to have the UI inside the Unity app. 

First of all we add 3 buttons to our unity-app, parallel to the buttons in the web-page (Connect, Start, Stop).

 
* Usage is documented in [unit manual WebGL: Interacting with browser scripting](https://docs.unity3d.com/Manual/webgl-interactingwithbrowserscripting.html) and demonstrated by [Code Mokey](https://www.youtube.com/channel/UCFK6NCbuCIVzA6Yj1G_ZqCg) in [video How to Send Data to Unity WebGL from Javascript or PHP](https://youtu.be/3g0N__K7Wlo).


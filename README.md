This code is beta and is not to be used by anyone for resale or trade.
There is NO WARRANTY of any kind.  Use at your own risk!
There are a few versions posted, use the latest for the most features.
NOTE: This app requires a CAN msg to identify the ACTIVE GEAR.  Your car may or may not support this. 
The app uses the MX-5 NC AT as a default setting that can be updated with custom setting for any car that supports Active Gear.

![Alt text description](ShiftTracev2.jpg) ![Alt text description](Screen_G's.png)




# ShiftTrace-Android
Android apk for tracing transmissin shift data, settings default to the MX-5 NC currently (settings to record the gear shift is specific to each car model).
Provisions to add different cars is there, you just need to know if your car supports CAN Active Gear details and what they are. See Active_Gear documents.

Requiremenst: Android 12 and up. Supports WiCAN Pro Wifi, and several bluetooth adaptors(OBDLink, Veepack).
Bluetooth is slow and not the best source for data in ms.

Install:  Search the net for sideload android apk.  In general it will self install if you click on it, once its on the phone, if the phone security allows.

## Platform
- Android 10 and newer
- Kotlin
- Jetpack Compose
- Material 3

## Application Overview
ShiftTrace is designed to record vehicle motion and GPS data
using the sensors built into an Android phone along with
CAN data.  RPM, Speed, Gear#.

The long-term objective is to measure:
- Automatic transmission shift interruption time.
- Manual transmission shift interruption time(Not currenty supported).
- Shift harshness.
- Acceleration changes during gear changes.
- Vehicle acceleration performance.

All recordings are stored locally on the phone as csv file.
CSV sessions are then exportable for review later. See ShiftTrace_Analizer

# Application Navigation

The application contains four main sections.

## 1. LIVE

The LIVE screen provides:

- Active vehicle identification.
- Shift interruption display in milliseconds.
- Shift harshness display.
- GPS speed.
- Linear acceleration.
- Gyroscope readings.
- Recording controls.
- CSV export(on History screen).

Shift interruption and harshness calculations

## 2. CARS

The CARS screen manages saved vehicles.
Supported functions:
- Add vehicle.
- Edit vehicle.
- Delete vehicle.
- Select active vehicle.
- Scroll through saved vehicles.

Vehicle information:
- Vehicle nickname.
- Year.
- Make.
- Model.
- Transmission type.
- Phone mounting location.
- Phone orientation.
- Screen direction.

Transmission types:
- AT - Automatic transmission.
- MT - Manual transmission. Note: MT have no support for CAN Gear Changes(future plans).

Mounting locations:
- Windshield.
- Console.

Phone orientations:
- Vertical (portrait).
- Horizontal (landscape).

Screen directions:
- Facing driver.
- Facing away.
- Facing upward.

Vehicle profiles are stored locally using SharedPreferences.
Deleting a vehicle profile does not delete its existing CSV recordings.

## 3. HISTORY - list of session csv files
The HISTORY screen displays saved recordings(sessions).
Recording files are stored in:
Download after Export

Recording filenames use the format:
ShiftTrace_YYYYMMDD_HHMMSS.csv

History displays:
- Vehicle name.
- Recording filename.
- Recording file size.
- Recording date and time.

Recordings from deleted vehicle profiles remain available
as archived vehicle recordings.

## 4. SETTINGS

Application-wide settings:
- Speed units: km/h or MPH.
- Acceleration units: m/s² or G.
- Dark appearance.
- Sensor configuration information.
- Local storage information.
- Application version.

Vehicle mounting settings remain part of each vehicle profile.  It is crutial that you get the 3 mount, orientation, and screen setting right in the Vehicle section and mount the phone in that orientation.
Mount in a SOLID position for best results. If the phone is bouncing its not going to be valid data. Recommendation is to lay the phone flat in the console of the NC 
on top the cup holder area with the cover door full backward and wedge phone so it can't move at all, for best readings. This position would be Mount:Console, Orientation:Vertical, Screen:Facing upward.
---

# Sensor Recording
The sensor recording manager uses Android sensor services.
And CAN data
## Motion Sensors

### Accelerometer
Records raw acceleration measurements.

### Linear Acceleration
Records acceleration measurements with gravity removed
by the Android sensor implementation.

### Gyroscope
Records angular velocity.

The motion sensor sampling period requested by the
application is 10,000 microseconds (100 Hz).
Actual delivery rates depend on the device.

## GPS
GPS recording includes:
- Speed in meters per second.
- Latitude.
- Longitude.
- Location accuracy.
- Elapsed realtime timestamp.
GPS location updates are requested at a 1-second interval.


# Data Storage
All data is stored locally.
Vehicle profiles:
SharedPreferences
Preference file:
shifttrace_profiles
Recording files:


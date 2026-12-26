# Gearchive Privacy Policy

Effective date: December 27, 2026

[한국어](./)

Gearchive ("the app") keeps photos of your running and swimming gear and records which gear you used for each workout. The app has no accounts and no server. Your records are stored only on your device.

## 1. Information the app handles

| Information | Where it comes from | What it is used for |
| --- | --- | --- |
| Workout records (start and end time, distance and average heart rate of runs and swims; notes and distance by swim stroke that you enter) | Read from Health Connect (read-only), or entered by you | Recording the gear used for each workout and calculating total shoe distance and gear use counts |
| Running routes (location coordinates) | The device's GPS, when you start recording a run in the app | Calculating distance, drawing your routes on the map, the "Route" section of the record card, and the location used to look up weather |
| Pools you add (name, lane length, location coordinates) | Entered by you. The location is the device's location at the moment you tap "Save current location" | Attaching the pool name to swim records and showing how many swims you did at each pool. When you open the app near a pool, the time is noted on the device (deleted after 60 days) and that pool is attached to the swim record from around that time |
| Photos (gear, yourself, race bibs, race certificates) | Photos you take or pick | Shown on the shoe rack, closet and race screens. Text in certificate photos is also read on the device to fill in the race name, date and result |
| Gear and race details (name, brand, purchase date, price, event and result of running and swimming races, and so on) | Entered by you | Shown on screen and used in totals |

The app does not change or delete records in Health Connect. Location is read in three cases only: from the moment you start recording a run until you finish it; once when you add a pool and tap "Save current location"; and once when you open the app, if you have saved a pool location and have already granted the location permission (to check whether you are near that pool). The app does not use the "Allow all the time" (background location) permission and does not read location while it is closed.

## 2. Where information is stored and for how long

- All information is stored only on your device, in the app's private storage. The developer cannot access it.
- It is excluded from Google account cloud backup. It may be included when you copy data directly from one device to a new one.
- It is kept until you delete it or uninstall the app.

## 3. Information that leaves the device

The app shows no ads and contains no analytics tools added by the developer, and it does not send your workout records or photos to anyone. Some information leaves the device only in the three cases below. Among them, Google's ML Kit sends the information listed in the table to Google for diagnostics and usage statistics of the feature.

| Recipient | Information sent | When | Purpose |
| --- | --- | --- | --- |
| Korea Meteorological Administration API Hub | The number of the 5 km grid cell that contains the starting point of your route, and the date and hour the workout started | When weather is fetched for a run recorded in the app | Showing temperature and wind on the record card |
| OpenFreeMap (map service) | The map area shown on screen, and the IP address that comes with the connection | When you view the My routes (map) screen, or open a record card that has a route | Showing the background map |
| Google (ML Kit) | Device information (manufacturer, model, OS version), app information (package name, version), device and per-installation identifiers, performance metrics, feature configuration (image format and resolution), input and output sizes, feature version, event types and error codes. The photos themselves are not sent | When the feature that removes the background of gear photos or the feature that reads text in certificate photos runs | Google's diagnostics and usage statistics (as part of providing on-device background removal and text recognition) |

- Exact location coordinates, your routes and the locations of pools you add are never sent anywhere.
- Weather is available only for runs that start inside the area covered by the Korea Meteorological Administration's forecast grid. For other runs, nothing is sent to it.
- The information ML Kit sends is the set of items listed in Google's ML Kit data disclosure (https://developers.google.com/ml-kit/android-data-disclosure) and is encrypted in transit. According to the same document, Google does not share this information with third parties. (Checked on 2026-12-10.)

## 4. When you send information out yourself

- **Share as image**: The app turns a record card into an image and passes it to the app you choose. You choose whether to include average heart rate, your photo, your note, distance by stroke, the pool name and your route. Purchase prices are never included.
- **Backup file**: A backup file created in Settings contains your workout records, photos, routes and saved pool locations and pool visit times as they are. You choose where to keep the file.

## 5. Permissions

| Permission | Used for | If you decline |
| --- | --- | --- |
| Health Connect: read exercise, distance, heart rate | Importing workout records | Workout records cannot be imported |
| Health Connect: read records older than 30 days | Getting the total distance of shoes you already own right | Only the last 30 days are imported |
| Health Connect: read in the background | Importing new workouts and notifying you without opening the app | Workouts are imported only when you open the app |
| Location (while using the app, precise) | Saving your route when you record a run in the app; saving a pool location and checking whether you are near a pool | You cannot record runs in the app. Pools can be added by name only, and the app cannot tell when you are near one |
| Notifications | New workout alerts and the notification shown while recording | No notifications |
| Camera | Taking photos of gear and of yourself | You can only pick photos from the album |

The app does not request storage permission. It reads only the photos and files you pick in the system picker.

The app also uses permissions that are granted without asking you: internet access and network state (for the weather, map and ML Kit described in section 3), foreground service (to keep a notification up and receive location while you record a run), and keeping the device awake and running after restart (to import new workouts in the background). These permissions are not used to read personal information.

## 6. Limits on the use of Health Connect data

Information read from Health Connect is used only for the features in section 1. It is not used for advertising, sale, sharing with third parties, credit evaluation or any other purpose, and it is not sent off the device.

## 7. Deleting information

- Settings → "Delete all my data" deletes the workout records, gear, photos, routes, races, pools and settings in the app at once.
- Uninstalling the app deletes the information stored on the device.
- You can revoke Health Connect permissions at any time in Health Connect settings.
- The app does not delete the original records in Samsung Health, other apps or Health Connect.

## 8. Children

The app is not directed to children under 14.

## 9. Changes

If this policy changes, the new version is posted on this page with a new effective date.

## 10. Contact

Gearchive — woongsengine@gmail.com

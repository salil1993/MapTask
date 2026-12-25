# MapTask

A small Android demo that lets you drop markers on a Google Map and keeps a SQLite-backed list of the places you tapped.

> Demo / learning project (2024). It is not production code.

## Features

- Google Map with the "My Location" layer and a blue current-location marker (requires location permission).
- Tap the map to add a marker; the tap is reverse-geocoded (Android `Geocoder`) to city, state and postal code.
- Each tapped location (latitude, longitude, city, state, pincode) is saved to a local SQLite table.
- Marker coordinates and zoom level are stored in SharedPreferences and the markers are redrawn on next launch.
- Long-press the map to clear all markers and the saved SharedPreferences data.
- A favourites screen (heart icon) lists the saved locations in a RecyclerView.

## Tech stack

- Language: Java
- minSdk 18, targetSdk / compileSdk 29, Android Gradle Plugin 3.4.2
- `com.google.android.gms:play-services-maps:17.0.0`
- `com.google.android.libraries.places:places:2.3.0` (declared; the Places models are present but the Places API is not otherwise used in the activities)
- `com.google.api-client:google-api-client-android:1.30.4`
- `androidx.appcompat:appcompat:1.1.0`, `com.google.android.material:material:1.1.0`, `com.android.support:support-v4:28.0.0`
- Android SQLite (`SQLiteOpenHelper`) and SharedPreferences for storage

## Build and run

1. Clone the repo and open it in Android Studio (an older Gradle/AGP setup; a matching Android Studio or an upgrade of the Gradle plugin may be needed).
2. Create a Google Maps API key with the "Maps SDK for Android" enabled (see https://developers.google.com/maps/documentation/android-sdk/get-api-key).
3. Put the key in `app/src/debug/res/values/google_maps_api.xml` (and `app/src/release/res/values/google_maps_api.xml` for release builds) as the `google_maps_key` string, replacing the value with `YOUR_MAPS_API_KEY`:

   ```xml
   <string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">YOUR_MAPS_API_KEY</string>
   ```

   Do not commit your real key. The Android manifest reads `google_maps_key`.
4. Run the `app` configuration on a device or emulator with Google Play services and grant the location permission.

## Project structure

```
app/src/main/java/com/example/mapdemo/
  MapsActivity.java        map, markers, geocoding, location updates
  FavouriteActivity.java   list of saved locations
  FavouriteAdapter.java    RecyclerView adapter
  Model/                   model classes
  util/SQLHelperClass.java SQLite helper (Location table)
app/src/debug|release/res/values/google_maps_api.xml   Maps key per build type
```

## Author

Salil Samdarshy - https://github.com/salil1993

**Name: Sai Tejaswi Koppuravuri**

**Class ID : 30**

**Partner Name: Lakshmana Kumar Mettu**

**Class ID : 35**

***

**Objective:**

_To create an android app using google maps API, to show the current location of the user with a marker._

**Feature:**

App shows the current location of the user and also displays the latitude and longitude values, above the marker.

**Steps:**

Initial step is to set up android studio and install required SDK tool. Then generate the google maps API key.

**Screenshot:**

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab%205/Documentation/Screen%20Shot%202018-09-24%20at%2012.15.20%20AM.png)

One we generate the key, the next step is to add the key to AndroidManifest.xml and then given permissions to the app in the same file.

 `<meta-data`
            `android:name="com.google.android.geo.API_KEY"`
            `android:value="@string/google_maps_key" />`
        `<meta-data`
            `android:name="com.google.android.gms.version"`
            `android:value="@integer/google_play_services_version" />`

The API Key is put in the place of @string/google_maps_key and the version of android play services is kept in the place of @integer/google_play_services_version.

`<uses-permission android:name="android.permission.INTERNET" />`
    `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />`
    `<uses-permission android:name="android.permission.CAMERA" />`
    `<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />`
    `<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />`

Inorder to get the location we require the above permissions to be added in the Androidmanifest.xml file, in which  ACCESS_FINE_LOCATION, ACCESS_COARSE_LOCATION are important.

**Screenshot:**

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab%205/Documentation/Screenshot_2018-09-23-11-01-12-387_com.google.android.packageinstaller.png)


 `   <Button`
        `android:id="@+id/main_btn_record"`
        `android:layout_width="wrap_content"`
        `android:layout_height="wrap_content"`
        `android:onClick="onLocationClick"`
        `android:text="Display Location"`
        `android:layout_marginTop="54dp"`
        `android:layout_below="@+id/main_btn_photo"`
        `android:layout_centerHorizontal="true"></Button>`

The above code displays the activity of button in order to display location.

**Screenshot:**

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab%205/Documentation/Screenshot_2018-09-23-10-58-17-244_com.example.rohithkumar.cameramapsapplication.png)


`ActivityCompat.requestPermissions(MyMapsActivity.this,`
                    `new String[]{Manifest.permission.ACCESS_FINE_LOCATION},`
                    `MY_PERMISSIONS_REQUEST_FINE_LOCATION);` 

The above part of Code is for requesting permissions ignorer to access the GPS of the phone.

**Screenshot:**


![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab%205/Documentation/Screenshot_2018-09-23-10-58-22-235_com.example.rohithkumar.cameramapsapplication.png)


`location =manager.getLastKnownLocation(LocationManager.GPS_PROVIDER);`

        `double latitude = location.getLatitude();`
        `double longitude = location.getLongitude();`
        `LatLng latlongval = new LatLng(latitude, longitude);`

The above part of code is for getting the users present latitude and longitude values. As the values of latitude and longitude are real values they are declared as double.

`mMap.addMarker(new MarkerOptions().position(latlongval).title("Current Position"+latlongval));`
        `mMap.moveCamera(CameraUpdateFactory.newLatLng(latlongval));`

The above part of code is to add the marker point in order to locate the  position and also to get the latitude and longitude values.

**Screenshot of the output:**

![](https://github.com/SaitejaswiK/CS551_team12_ICP/blob/master/Lab%205/Documentation/Screenshot_2018-09-23-10-58-06-183_com.example.rohithkumar.cameramapsapplication.png)

[Video URL](https://drive.google.com/file/d/1lvMSnqLuPoqZHp4m96DqvvbjFwfyBUaT/view?usp=sharing)

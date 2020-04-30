A Google Maps API key is need for this application to function. A key can be placed in the `buenaire.Android` project > `AndroidManifest.xml` file at `"YOUR_KEY_HERE"`.

    <application android:label="buenaire.Android">
        <meta-data android:name="com.google.android.maps.v2.API_KEY" android:value="YOUR_KEY_HERE" />
        <meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" />
    </application>
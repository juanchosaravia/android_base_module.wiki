Welcome to the android_base_module wiki!

To use the Drawer you must:

1. Extend BaseDrawerActivity class.

2. Create in the resource files:

2. 1. Menu items:

File: res/menu/drawer.xml

```XML
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <group android:checkableBehavior="single">
        <item
            android:id="@+id/drawer_btn_1"
            android:checked="true"
            android:title="Button 1"/>
        <item
            android:id="@+id/drawer_btn_2"
            android:icon="@drawable/abc_ic_menu_selectall_mtrl_alpha"
            android:title="Button 2"/>
    </group>
</menu>
```

2.2. Drawer Header:

File: res/layout/drawer_header.xml

```XML
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:layout_width="match_parent"
              android:layout_height="150dp"
              android:theme="@style/ThemeOverlay.AppCompat.Dark"
              android:orientation="vertical"
              android:gravity="bottom|center">

</LinearLayout>
```
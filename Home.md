# Android Motion Sensors
## Overview
Motion sensors are just that, they monitor the motion of a device. There are eight Android motion sensors that may be seen on a device. They are the accelerometer, gyroscope, gravity, linear acceleration, rotation vector, significant motion, step counter, and step detectors. The two that will be used in this tutorial are the gyroscope and accelerometer. The gyroscope measures a device's rotation on three axes: x, y, and z. This is the one that detects the spinning and turning of a device. The accelerometer measures the acceleration force that is applied to the three axes with the force of gravity. This is the one that detects shaking and tilting. 

The demo application you will create will be using these sensors to move an image on the screen to the desired location. The user must be able to move the phone quickly enough and with enough of an angle to get it to the right location quickly. They won't have much time.

## Getting Started
For implementing the app you will need: 
* A physical Android device with motion sensors. Note: You will not be able to test motion sensors on an emulator. (I tried) 
* Android Studio

## Step-by-step coding instructions
### Create a Story
For the beginning of the tutorial, I would like for you to come up with a story that will involve a person trying to catch an item. The story that this tutorial will follow is one where someone who is about to propose has to catch a ring thrown by their friend! If you do not want to come up with your own story, feel free to use the images and story this tutorial provides. If you choose to follow the tutorial you will need to download these [photos](https://github.com/shongsyvilay/ringcatcher/tree/master/app/src/main/res/drawable-xxhdpi).

### Setting up the main page
Begin by creating a new project and use an empty activity. Name it whatever you please, everything else will be default except for the minimum SDK which will be filled in as API 19: Android 4.4 (KitKat). After you hit finish, the IDE will need a few seconds to set up all the files. 

Once it is finished loading,  drive down to the **app/res/layout** folder and open up the activity_main.xml file. Delete the default TextView and insert the following code (this is using the _fireworks_ photo, but feel free to use your own photo): 
```

    <Button
        android:id="@+id/startButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:backgroundTint="@color/dark_gray"
        android:rotation="90"
        android:text="@string/push_to_start_ring_catcher"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <ImageView
        android:id="@+id/fireworksView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:contentDescription="@string/fireworks"
        android:rotation="90"
        android:scaleType="fitXY"
        android:scaleX="2"
        android:src="@drawable/fireworks"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
```
This is adding a button and background photo to our main activity.


## Further Discussion/Conclusions

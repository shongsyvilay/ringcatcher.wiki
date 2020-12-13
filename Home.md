# Android Motion Sensors
## Overview
Motion sensors are just that, they monitor the motion of a device. There are eight Android motion sensors that may be seen on a device. They are the accelerometer, gyroscope, gravity, linear acceleration, rotation vector, significant motion, step counter, and step detectors. The two that will be used in this tutorial are the gyroscope and accelerometer. The gyroscope measures a device's rotation on three axes: x, y, and z. This is the one that detects the spinning and turning of a device. The accelerometer measures the acceleration force that is applied to the three axes with the force of gravity. This is the one that detects shaking and tilting. 

The demo application you will create will be using these sensors to move an image on the screen to the desired location. The user must be able to move the phone quickly enough and with enough of an angle to get it to the right location quickly. They won't have much time.

Random note: missed opportunity was to make the game COVID-Dodger. Ah well. 

## Getting Started
For implementing the app you will need: 
* A physical Android device with motion sensors. Note: You will not be able to test motion sensors on an emulator. (I tried) 
* Android Studio
* Download the [colors.xml](https://github.com/shongsyvilay/ringcatcher/tree/master/app/src/main/res/values/colors.xml), [strings.xml](https://github.com/shongsyvilay/ringcatcher/tree/master/app/src/main/res/values/strings.xml), and [style.xml](https://github.com/shongsyvilay/ringcatcher/tree/master/app/src/main/res/values/style.xml) files

## Step-by-step coding instructions
### Create a Story
For the beginning of the tutorial, I would like for you to come up with a story that will involve a person trying to catch an item. The story that this tutorial will follow is one where someone who is about to propose has to catch a ring thrown by their friend! If you do not want to come up with your own story, feel free to use the images and story this tutorial provides. If you choose to follow the tutorial you will need to download these [photos](https://github.com/shongsyvilay/ringcatcher/tree/master/app/src/main/res/drawable-xxhdpi) eventually.

### Setting up the main page
Begin by creating a new project and use an empty activity. Name it whatever you please, everything else will be default except for the minimum SDK which will be filled in as API 21: Android 5.0 (Lollipop). After you hit finish, the IDE will need a few seconds to set up all the files. This section will be mainly copying and pasting since you should know how the following code operates and is not the subject of the tutorial.

Once it is finished loading, replace the default colors.xml, strings.xml, and style.xml files in the **app/res/layout/values** folder. If you are also using the tutorial's photos download those as well in the link above and put them in the **app/res/layout/drawable** folder. A prompt will show up saying that the files already exist, go ahead and click on _Overwrite for all_. After that drive, down to the **app/res/layout** folder and open up the activity_main.xml file. Delete the default TextView and insert the following code (this is using the _fireworks_ photo, but feel free to use your own photo): 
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

    <TextView
        android:id="@+id/spotText"
        android:layout_width="411dp"
        android:layout_height="27dp"
        android:background="#90000000"
        android:gravity="center"
        android:rotation="90"
        android:text="@string/spotText"
        android:textColor="@color/white"
        android:visibility="invisible"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toStartOf="@+id/startButton"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <Button
        android:id="@+id/nextButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="32dp"
        android:backgroundTint="#90000000"
        android:rotation="90"
        android:text="@string/next"
        android:textColor="@color/white"
        android:visibility="invisible"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <ImageView
        android:id="@+id/friendsView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:contentDescription="@string/friends"
        android:rotation="90"
        android:scaleType="fitXY"
        android:scaleX="2"
        android:scaleY=".75"
        android:src="@drawable/friends"
        android:visibility="invisible"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/friendsText"
        android:layout_width="528dp"
        android:layout_height="72dp"
        android:background="#90000000"
        android:gravity="center"
        android:paddingStart="10dp"
        android:paddingTop="5dp"
        android:paddingEnd="1dp"
        android:rotation="90"
        android:text="@string/friendsText"
        android:textColor="@color/white"
        android:visibility="invisible"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toStartOf="@+id/startButton"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <Button
        android:id="@+id/beginButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="32dp"
        android:backgroundTint="#90000000"
        android:rotation="90"
        android:text="@string/begin"
        android:textColor="@color/white"
        android:visibility="invisible"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent" />
```
Should look similar to (depending on the device the image will show correctly) :
![main](https://github.com/shongsyvilay/ringcatcher/blob/master/tutorial/mainimg.png)
This is adding our story's text, buttons, and background photos. If you are creating your own story, change the backgrounds in the ImageView by editting the ```android:src=@drawable/[filename]``` and modify the TextViews ```android:text="@string/[string-name]``` with your own story. Then we are going to go back _MainActivity_ and insert the following code in the ```onCreate(savedInstanceState: Bundle?)``` function.

```
override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        this.requestWindowFeature(Window.FEATURE_NO_TITLE); this.getWindow().setFlags(
            WindowManager.LayoutParams.FLAG_FULLSCREEN,
            WindowManager.LayoutParams.FLAG_FULLSCREEN)
        setContentView(R.layout.activity_main)

        val startButton = findViewById<Button>(R.id.startButton)
        val nextButton = findViewById<Button>(R.id.nextButton)
        val beginButton = findViewById<Button>(R.id.beginButton)
        val spotText = findViewById<TextView>(R.id.spotText)
        val fireworksView = findViewById<ImageView>(R.id.fireworksView)
        val friendsView = findViewById<ImageView>(R.id.friendsView)
        val friendsText = findViewById<TextView>(R.id.friendsText)

        startButton.setOnClickListener {
            startButton.visibility = View.GONE
            spotText.visibility = View.VISIBLE
            nextButton.visibility = View.VISIBLE
        }

        nextButton.setOnClickListener {
            spotText.visibility = View.GONE
            fireworksView.visibility = View.GONE
            friendsView.visibility = View.VISIBLE
            friendsText.visibility = View.VISIBLE
            nextButton.visibility = View.GONE
            beginButton.visibility = View.VISIBLE
        }
```
Now that we are all done with the setup, let's get to the fun part.

### Setting up the game page
Create a new activity by right-clicking the folder holding _MainActivity_, then _New -> Activity -> Empty Activity_ ![newactivity](https://github.com/shongsyvilay/ringcatcher/blob/master/tutorial/newact.png)
Once your new activity is created, I called mine RingCatcher, open up the activity's layout xml and from here change the ```ConstraintLayout``` to ```FrameLayout``` as shown in the picture. ![layoutchange](https://github.com/shongsyvilay/ringcatcher/blob/master/tutorial/layoutchange.png)

Then paste the following code to add the background and the images that we will be moving with motion sensor. As before, if you wish to use a different background and images, feel free to do so. 
```
 <ImageView
        android:id="@+id/waterysidewalk"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:contentDescription="@string/water"
        android:rotation="90"
        android:scaleX="2"
        android:scaleY="1.5"
        app:srcCompat="@drawable/waterysidewalk" />

    <ImageView
        android:id="@+id/justfriend"
        android:layout_width="100dp"
        android:layout_height="105dp"
        android:contentDescription="@string/justfriend"
        android:rotation="90"
        android:src="@drawable/justfriend" />

    <ImageView
        android:id="@+id/hand"
        android:layout_width="41dp"
        android:layout_height="wrap_content"
        android:contentDescription="@string/hand"
        android:rotation="90"
        android:rotationY="30"
        app:srcCompat="@drawable/hand" />

    <ImageView
        android:id="@+id/ring"
        android:layout_width="27dp"
        android:layout_height="38dp"
        android:contentDescription="@string/ring"
        android:rotation="90"
        app:srcCompat="@drawable/ring" />

    <TextView
        android:id="@+id/result"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:gravity="center"
        android:rotation="90"
        android:text="@string/you_caught_it"
        android:textColor="@color/white"
        android:visibility="invisible"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
```

And now for the fun part.

### Getting physical
Now we are going back to the _RingCatcher_ file. First, we are going to use a SensorManager to check whether the sensors we need on the device are available. To the main activity, we are going to declare a sensorManager variable and in the ```onCreate(savedInstanceState: Bundle?``` function we are going to initialize the sensorManager with the device's services. Like so and don't forget to import your packages: 

```
class RingCatcher : AppCompatActivity() {

    private lateinit var sensorManager: SensorManager

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        this.sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
    }
}
```
The sensorManager will be used to tell us which sensors we have available on the device, registering and unregistering event listeners, and it will return the values from those sensors to our application. If you would like to look at the list of what the SensorManager can do go [here](https://developer.android.com/reference/android/hardware/SensorManager). It can also give you the gravity of the Death Star in Empire units.

Within the same _onCreate()_ function we are going to ask the sensorManager to find the sensors we are looking for and return them to us if they are not null. The _let _function is going to help us with null checks.

```
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        this.sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager

        sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)?.let {
            this.accelerometer = it
        }

        sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE)?.let {
            this.gyroscope = it
        }
    }
```

So far your code should look similar to:
![sensorCode1](https://github.com/shongsyvilay/ringcatcher/blob/master/tutorial/sensorMang2.png)

Next, we need to implement the SensorEventListener which will receive the data collected by the sensor. We are going to implement at the class level like so: ```
class RingCatcher : AppCompatActivity(), SensorEventListener```. An error will appear that will tell you to _Implement members_ which will go ahead and do. Select both options, hit _OK_, and delete the TODOS. We will not be using the _onAccuracyChanged()_, but we will use _onSensorChanged()_. The _onSensorChanged()_ function is called whenever a sensor reports a new value. The SensorEvent object's data includes new data that the sensor collected, the data's accuracy, the sensor, and a timestamp that the data was generated. 

Like mentioned before, the sensorManager can be used to register and unregister eventlisteners. We are now going to do just that. There are two functions that we need to override and they are _onResume()_ and _onPause()_. We registering the listeners during _onResume()_ instead of _onCreate_, because if the app were to go in the background and the user returns, then the listeners would no longer be there after a pause. The _registerListener()_ requires three inputs: the sensoreventlistener, the sensor, and the sampling period. The code should like like so
```
    override fun onResume() {
        super.onResume()
        sensorManager.registerListener(this, accelerometer, SensorManager.SENSOR_DELAY_NORMAL)
        sensorManager.registerListener(this, gyroscope, SensorManager.SENSOR_DELAY_NORMAL)
    }

    override fun onPause() {
        super.onPause()
        sensorManager.unregisterListener(this, accelerometer)
        sensorManager.unregisterListener(this, gyroscope)
    }
```

Now that we have our sensors ready to go, let's put them to use. 

In RingCatcher, the _friend_ image moves randomly and will drop our ring from that area. We need to grab those ImageViews from our layout and to make sure that our _friend_ does not go too far off the screen we need to get the height and width of the device's screen. This information is going to get packed into our _onCreate_ function. 
```
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        val friend = findViewById<ImageView>(R.id.justfriend)
        val ring = findViewById<ImageView>(R.id.ring)
        val displayMetrics = DisplayMetrics()
        windowManager.defaultDisplay.getMetrics(displayMetrics)
        val width = displayMetrics.widthPixels
        val height = displayMetrics.heightPixels

        this.sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)?.let {
            this.accelerometer = it
        }

        sensorManager.getDefaultSensor(Sensor.TYPE_GYROSCOPE)?.let {
            this.gyroscope = it
        }
    }

```

Then we are going to generate random floats (putting into account the size of our images) so that we can move our _friend_ and _ring_ to the same random spot on the screen. To move the images, we are going to use X and Y translations. This code will also go inside the _onCreate()_ function and underneath the ```val height``` initialization. The extra 150.0F for the ring is to move close to the _friend's_ hand to simulate a toss.
```
        val randomFloat1 = (50..width-friend.width).random().toFloat()
        val randomFloat2 = (0..height-friend.height).random().toFloat()
        friend.translationX = randomFloat1
        friend.translationY = randomFloat2
        ring.translationX = randomFloat1 + 150.0F
        ring.translationY = randomFloat2
```

Finally, we want to animate the _ring_ falling after it has appeared on the screen. Android has an easy way of doing this by using the _ObjectAnimator_ class. In our game, we are going to animate the ring falling down, but there are ways to animate a loop rather than straight down. Again, in the _onCreate()_ function we are going to add the last bit.
```
        ObjectAnimator.ofFloat(ring, "translationX", 100F).apply {
            duration = 7000
            start()
        }
```

This tutorial is getting a little long, so I will be summing up this last bit here. After the translations have taken effect, we need to know the locations of our images, and to do this we use the _getLocationInWindow()_ function. This function gets the positions and stores them into the array. We will do this for the ring and the current position of the hand. I just noticed the error in this code, but finding the hand location should be done after the translation. I apologize for this error. This may not make a huge difference though since the _onSensorChanged()_ function is called each time there is a change so each incremental change is accounted for. 

Moving on. Depending on the sensor type changes will be made to the hand in small ways. The reason I left them separately would be so the user could notice how each sensor moved the hand differently. The sensor values had to be multiplied to notice a difference in movement. The second part of the code is detecting whether the images are overlapping. If they overlap before the ring gets to the water, then we have a catch! If they don't, then looks like someone needs to buy a new ring...
```
    override fun onSensorChanged(event: SensorEvent?) {
        val firstPosition = IntArray(2)
        val secondPosition = IntArray(2)
        val hand = findViewById<ImageView>(R.id.hand)
        hand.getLocationInWindow(firstPosition)

        val ring = findViewById<ImageView>(R.id.ring)
        ring.getLocationInWindow(secondPosition)

        when (event?.sensor?.type) {
            Sensor.TYPE_ACCELEROMETER -> {
                hand.translationX += event.values[0] * 1.5f
                hand.translationY += event.values[1] * 1.5f
            }

            Sensor.TYPE_GYROSCOPE -> {
                hand.translationY += (event.values[0] * 100)
                hand.translationX += (event.values[1] * 100)
            }
        }

        if(secondPosition[0] < 200 && !caught) {
            val result = findViewById<TextView>(R.id.result)
            result.text = getString(R.string.resultBad)
            result.visibility = View.VISIBLE
            sank = true
        }

        if(firstPosition[0] in secondPosition[0]-25..secondPosition[0]+25 && firstPosition[1] in secondPosition[1]-25..secondPosition[1]+25 && !sank) {
            val result = findViewById<TextView>(R.id.result)
            result.text = getString(R.string.you_caught_it)
            result.visibility = View.VISIBLE
            caught = true
        }
    }

```
Lastly, for this tutorial, we need to move back to the _MainActivity_ file to set a listener onto the button to make all the magic happen. 
```
        beginButton.setOnClickListener {
            val intent = Intent(this, Game::class.java)
            startActivity(intent)
        }
```

The final screen should look like this.
![final](https://github.com/shongsyvilay/ringcatcher/blob/master/tutorial/game2.png)

## Further Discussion/Conclusions
 Coding the motion sensors in a device is much easier than was initially expected. Testing the code, on the other hand, was much more difficult. I do not know if there are other alternatives to implementing motion sensors, but this implementation is from the Android documents. I believe this implementation is how they suggest it be done.[Here is the motion sensor documentation](https://developer.android.com/guide/topics/sensors/sensors_motion)[And here is the complete source code](https://github.com/shongsyvilay/ringcatcher)

Thanks everyone!
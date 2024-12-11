# Overview
In this tutorial, I will go over how to work with WearOS, how it compares to basic Android development, how to replicate my project, and some of the difficulties I came across and how to fix them. To start, I chose to work with WearOS to make an app that I've wanted for a long time. Most of the health apps are fairly well automated and detect stuff by themselves, but I'm not sure if I drink enough water, so I'd like to be able to keep track of it. Unfortunately, one of the few widgets that does not have that automatic detection is the water tracker, and frankly I'm too lazy to do it manually all of the time. So the plan is to make a simple water tracker, but use some of the sensors to detect whenever you drink:

# Getting Started
Describe the software development environment, the reader will need on his/her machine to complete your tutorial, including things like IDE version, dependencies, and jump off links on where to download, install tutorials, etc.
Before we get into coding, we need to go over IDE and dependencies. First, the IDE you need is [Android Studio](https://developer.android.com/studio). The version does not really matter, since it's most backwards compatible, so it's safest to just use the most recent version. Beyond that, I didn't really use any special, external libraries. I did make use of the experimental Material3, but that can be auto-detected by Android Studio and implemented. Using some external libraries can get really difficult due to the limitations of the program being performed on a watch, so I limited it as much as I could. I'll get more into the reasons why I skipped authentication and firebase/database usage later, but the main reason is that authentication via google on a watch is significantly more difficult, due to the small size, and differences between Google and Samsung and other WearOS users (which makes firebase harder).

# Step-by-step Coding instructions
## 1. Basic app: Display and counter
To start, open a new project in Android Studio. Then, select Wear OS from the side, and create an Empty Wear App. Choose the name wisely, because it's not very intuitive to alter it later. For the minimum SDK, choose API 31, as it is required later for the AlertDialog. Finally, the Build configuration languate should be Kotlin DSL. That's not really required, but it's easier to work with. Then, wait a little bit for the initial build to finish. 

![studio64_mjZdlaBAdp](https://github.com/user-attachments/assets/5213d0e7-b11a-4eee-ba79-eebe3d8d32b0)
![studio64_h01lhKqFuf](https://github.com/user-attachments/assets/90475bba-6f0e-45f6-996b-48dbd94faff2)

After the build is finished, you can start working with the code. It's easiest to start with a design and then build around it, so you have an idea of what you want or how things should work, so let's begin with the basic water amount counter. First, lets just focus on a value display and an increment and decrement button. Within MainActivity.kt, if we replace the internals of the Greeting() function with the following:

```
Column(horizontalAlignment = Alignment.CenterHorizontally) {
    Text(
        text = "0"
    )

    Row(horizontalArrangement = Arrangement.Center) {
        Button(
            onClick = {},
            colors = ButtonDefaults.secondaryButtonColors(),
        )
        { /** Button Content goes here */ }
        Button(
            onClick = {},
            colors = ButtonDefaults.secondaryButtonColors(),
        )
        { /** Button Content goes here */ }
    }
}
```

Then, we have two basic buttons, with no functionality and no contents, and an text box with a placeholder. Note that the "horizonal___" is to center all of the items, and the colors are based on the device's theme, which significantly reduces our work. However, that's really boring, so the next step is to spice it up a little bit with some images. Of course, images are not very straight forward here. You can't just paste them in like with most other things. First, we want to choose our [material design icons](https://fonts.google.com/icons). I went with 'full_water', 'add', and 'remove'. Size and color for these do not really matter at this point for the icons, just know that if you choose a really small icon and then draw it larger later, there might be some resolution issues. Choose whatever icons you like, and download the **SVG** version of the file. Then, navigate back to Android Studio and right click on 'res', select 'New>', and select 'Vector Asset'. 

![dvWw1xUvI1](https://github.com/user-attachments/assets/d083663d-fb5a-4ca9-b2cf-2877d43e99be)

Then, select 'Local file (SVG, PSD)', and navigate to the location of the file under the 'Path: ' section. Finally, rename it whatever you want and click 'Next' and 'Finish', and now your image is available for use. By using variations of the following code, we can add our icons:

```
Image(
    painterResource(id = R.drawable.water_full_16dp), //water_full_16dp was the name of my full water file
    contentDescription = null, // Accessibility description for the image
    modifier = Modifier.size(70.dp), // Size of the image. If on a button, be careful that this is smaller than the button
    colorFilter = ColorFilter.tint(color = MaterialTheme.colors.primary) // Color the image. This is why the color at the initial download doesn't really matter.
)
```

Your end product here should look something like this:

![studio64_WoOCIEtnpC](https://github.com/user-attachments/assets/862560aa-5341-44d4-8f97-fc87d7fcee2d)

It is at this point that we should develop the basic ViewModel to handle operations, such as tracking the water number or adding to it. So, create a new Kotlin Class, and name it something like 'WaterViewModel'. A basic ViewModel usually has the following skeleton:

```
class WaterViewModel: ViewModel() { }
```

Just for now though, trust me that we would rather use the following one: (I'll explain more when dealing with sensors)

```
class WaterViewModel(application: Application) : AndroidViewModel(application) { }
```

Use that instead of the initial 'class WaterViewModel {}' and we are all set to start the work. We have 3 things we want to make here: 1 variable and two functions, each of which correspond to an element in our display. First, we need a value to track the water amount, which I will call 'drank', just for fun. To do so, we use the following code: 
```
// View Model Variables (Non-sensor)
private val _drank = MutableLiveData<Int>()
val drank: LiveData<Int> get() = _drank
```
LiveData means that the MainActivity can see it, while MutableLiveData means that it can be edited. For safety reasons we don't want the display to be able to directly alter the variables in the viewModel, so the REAL one is private (_drank), while the other immutable and just returns a copy of _drank. 
Next, we want increment and decrement methods. These are written as follows:

```
/** Basic Functionality Functions */
fun increment() {
    _drank.postValue(_drank.value?.plus(1))
}

fun decrement() {
    if (_drank.value != 0) {
        _drank.postValue(_drank.value?.minus(1))
    }
}
```

First, due to the way the LiveData types work, we can't just add or subtract one to it, we have to access the value within it instead. So, to view the value, we view _drank.value. Then, to alter it, we do _drank.value?.plus(1) (or minus(1)), but doing that directly isn't super safe, so we use _drank.postValue() to alter it instead.

Finally, we hook the ViewModel up to the MainActivity. Here we find the second difficulty I encountered (the first was putting in images). Usually, you would put the following code into the Composable's arguments area (Gretting() here unless you changed its name):
```
Greeting(vm: WaterViewModel = viewModel())
```
Which would automatically pull the same view model each time, allowing for persistence and eliminating some need for argument/parameter chains to pass it down to everyone who needs it. In this case though, WearOS tends to use *similar* but different libraries, which means that can't be used in this case, and instead should be called as follows and then be passed down via arguments to where it is needed. Within MainActivity:
```
val vm: WaterViewModel by viewModels()
```
Then, pass that into Greeting, and we can use it now. To connect the buttons, in the respective ```onClick = {}```'s, add the ```vm.increment``` and ```vm.decrement()``` method calls. Then, at the top, reference the variable used to count drink amounts. In my case, this is ```drank``` so I call ```val drank = vm.drank.observeAsState()```. ObserveAsState just means that it is observing it from a ViewModel, and if it changes, it should rebuild the module. Now, we can move on to sensors.

## 2. Implement sensors and develop model
My next great difficulty was deciding which sensors to use for this project. The [Android Developer Wiki](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview) lists a ton of sensors--some hardware, but most software-- to choose from. Thankfully, it also lists the sensors used specifically for [monitoring the motion of a device](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion), but of course there is also quite a few listed there. At first, I thought to use the gyroscope to measure rotation, but with some testing I notice that it measures more of a variable change in orientation, resetting to 0 whenever it stops moving, which would make it incredibly difficult to work with. Fortunately, there is a software based Rotation Vector sensor that can be used to measure orientation from the basic, flat watch position. Of course, that only measures orientation, which is only enough to detect hand orientation, but not change in elevation. Of course, you lift a cup (normally) to drink water from it, so the Linear Acceleration sensor is best for that. It is essentially just the accelerometer, but it doesn't factor in gravity, which makes it easier to work with. So, the two sensors to use are the Rotation Vector and the Linear Acceleration Sensors.

Sensors are a little tricky to work with. Similarly to shared memory, or dynamically allocated arrays, they need to be started up when you use them, and stopped once you are done with them. The first step of initialization is defining the Sensor and its Listener:
```
private val sensorManager = application.getSystemService(Context.SENSOR_SERVICE) as SensorManager

// Accelerometer
private val accelerometerSensor = sensorManager.getDefaultSensor(Sensor.TYPE_LINEAR_ACCELERATION)
private val accelerometerListener = LinearAccelerationListener(this)

// Rotation Sensor
private val rotationSensor = sensorManager.getDefaultSensor(Sensor.TYPE_ROTATION_VECTOR)
private val rotationListener = RotationListener(this)
```

Then, we need a place to store the output from the Sensors:
```
// Accelerometer
private val _accelerometerData = MutableStateFlow(Triple(0f, 0f, 0f))
val accelerometerData: StateFlow<Triple<Float, Float, Float>> = _accelerometerData.asStateFlow()

// Rotation Sensor
private val _rotationData = MutableStateFlow(Triple(0f, 0f, 0f))
val rotationData: StateFlow<Triple<Float, Float, Float>> = _rotationData.asStateFlow()
```

Notably, we are using StateFlow's here, which are different from the usual LiveData. They are [fairly similar](https://stackoverflow.com/questions/69042012/livedata-vs-stateflow-should-we-switch-from-live-data-to-state-flow), except StateFlow's require initial values, and don't stop when the screen turns off.

Now, within the init, we register our listeners:
```
init {
    sensorManager.registerListener(accelerometerListener, accelerometerSensor, SensorManager.SENSOR_DELAY_NORMAL)
    sensorManager.registerListener(rotationListener, rotationSensor, SensorManager.SENSOR_DELAY_NORMAL)
}
```
And for safety, when cleared, we unregister those listeners
```
override fun onCleared() {
    super.onCleared()
    sensorManager.unregisterListener(accelerometerListener)
    sensorManager.unregisterListener(rotationListener)
}
```

Of course, this won't work *just* yet, and you may have noticed that LinearAccelerationListener and RotationListener are undefined, and that's exactly because we have not defined them yet. You'll want to make two more Kotlin Class Files, named appropriately. The code for the Rotation Listener is as follows:
```
class RotationListener(private val viewModel: WaterViewModel) : SensorEventListener {
    override fun onSensorChanged(event: SensorEvent) {
        if (event.sensor.type == Sensor.TYPE_ROTATION_VECTOR) {
            // Translate event into a rotation matrix
            val rotationMatrix = FloatArray(9)
            SensorManager.getRotationMatrixFromVector(rotationMatrix, event.values)

            // Translate rotation matrix into orientation angles
            val orientationAngles = FloatArray(3)
            SensorManager.getOrientation(rotationMatrix, orientationAngles)

            // Round all values to a tenth.
            val yaw = round(orientationAngles[0] * 10) / 10 // Yaw (Rotation around Z axis) 
            val pitch = round(orientationAngles[1] * 10) / 10 // Pitch (Rotation around X axis)
            val roll = round(orientationAngles[2] * 10) / 10 // Roll (Rotation around Y axis)

            viewModel.updateRotationData(yaw, pitch, roll)
        }
    }

    override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) {
        // Handle accuracy changes if needed
    }
}
```
Rotation is particularly weird, because it does not just produce the 3 orientation values that plane or helicopter pilots (or 3D modelers) may be familiar with, yaw, pitch, and roll. First, it has to get translated into a matrix, and *then* into the orientation values. You'll notice that viewModel.updateRotationData(...) is not defined yet, and you'll see something similar in the next listener class, but I'll get to that soon. The code for the Linear Acceleration Listener is as follows:
```
class LinearAccelerationListener(private val viewModel: WaterViewModel) : SensorEventListener {
    override fun onSensorChanged(event: SensorEvent) {
        if (event.sensor.type == Sensor.TYPE_LINEAR_ACCELERATION) {
            val x = round(event.values[0] * 1000) / 1000 // Acceleration along the x-axis
            val y = round(event.values[1] * 1000) / 1000 // Acceleration along the y-axis
            val z = round(event.values[2] * 1000) / 1000 // Acceleration along the z-axis

            viewModel.updateAccelerometerData(x, y, z)
        }
    }

    override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) {
        // Handle accuracy changes if needed
    }
}
```
This one is much simpler, since the values are there raw. Notably, for both listeners, we round the values via ```round(value * 10..) / 10...``` (this just rounds to as many decimal places as you have zeros in the '10...', so for 1000, you get 3 decimal places). Linear acceleration is a lot more volatile in value, so it's more important to keep the digits significant, while rotation can get some clean cut values, so you don't need that same specificity. For those update___Data(x, y, z) methods, the code goes in the viewModel, and is as follows: 
```
/** Sensor Functions */
    fun updateRotationData(yaw: Float, pitch: Float, roll: Float) {
        _rotationData.value = Triple(yaw, pitch, roll)
    }

    fun updateAccelerometerData(x: Float, y: Float, z: Float) {
        _accelerometerData.value = Triple(x, y, z)
    }
```
Very simple, just store the values into the data.

Now, we get into the modeling portion of it, and I chose to break it down into 5 steps, rather than use some equation or similarity score item. The cause of that change is because of the difficulty of logging while using the sensors. To accurately use the sensors, you need to use the values gained by operating the app while it is on your arm. However, when doing it this way, the println()'s do not go to the computer. On the opposite side, the println's do work with the simulated watch, but the movement is very difficult to simulate, since you can only change one axis of movement/rotation at a time. So, I broke it down into the following 5 steps:

1. User grabs a glass of water (rotation)
2. User lifts the glass of water (acceleration)
3. User tilts the glass of water to drink it (rotation)
4. User lowers the glass (acceleration)
5. User places the glass back on the surface (rotation)

By testing these values, you can get a relatively good model for when someone is drinking water. Of course there are complications like the fact that hand movements are not quite monodirectional. When grabbing a cup, your hand is not always perfectly perpendicular to the table, and the same applies when drinking. So to fix this, we add a level of tolerance within the model, like if the pitch is within 0.3 when grabbing the cup and the roll within 0.5, and vice versa when drinking (perpendicular motion to grabbing the drink). The other issue is simple resting hand movements, like moving your arm from resting on a table to propping up your chin, and we supplement in the following section.

The finished update__Data methods from this section are as follows:

```
fun updateRotationData(yaw: Float, pitch: Float, roll: Float) {
    // How close to the exact should the values be? Roll is more variable than pitch in this case.
    var pitchTolerance = 0.3f
    var rollTolerance = 0.5f

    // Hand on drink, on level surface:
    if ((pitch >= 1.5f - pitchTolerance && pitch <= 1.5f + pitchTolerance) || (pitch >= -1.5f - pitchTolerance && pitch <= -1.5f + pitchTolerance)) {
        if (roll >= 0f - rollTolerance && roll <= 0f + rollTolerance) {

            // Grabbing drink
            if (_glassObtained.value == false) {
                _glassObtained.postValue(true)
                startTime = SystemClock.elapsedRealtime()
                println("Glass Obtained")
            }
        }
    }

    // Variability switches, now that the movement is perpendicular.
    pitchTolerance = 0.5f
    rollTolerance = 0.3f

    // Pouring drink into mouth (Drink perpendicular now)
    if (_glassRaised.value == true && ((roll >= 1.5f - rollTolerance && roll <= 1.5f + rollTolerance) || (roll >= -1.5f - rollTolerance && roll <= -1.5f + rollTolerance))) {
        if (pitch >= 0f - pitchTolerance && pitch <= 0f + pitchTolerance) {
            _glassEmpty.postValue(true)
        }
    }

    _rotationData.value = Triple(yaw, pitch, roll)
}
```
```
fun updateAccelerometerData(x: Float, y: Float, z: Float) {
    if (y >= 1.0f) {
        // After getting the drink, lift it
        if (_glassObtained.value == true) {
            startTime = SystemClock.elapsedRealtime() // Reset clock.
            _glassRaised.postValue(true)
        }
    } else if (y <= -1.0f) {
        // After drinking, lower the glass
        if (_glassEmpty.value == true) {
            _glassLowered.postValue(true)
        }
    }

    _accelerometerData.value = Triple(x, y, z)
}
```

## 3. Upgrade model based on outlier movements
First, when we grab and lift water, and then decide not to drink it, we want to reset the event chain, so that if we touch our mouth later, it doesn't think we are drinking. To do this, we just check the boolean values, and if we grab a drink, lift it, and then lower it, without tilting our hand, we just reset the boolean values. Very simply, we just allow negating actions to negate the associated booleans. This only really applies to the first 3 steps, as after the 3rd step, the water is considered gone, and the counter should go up.

For extraneous movements, like propping your chin, or fiddling with your hands, we just implement a simple timer. If the user 'grabs a water' but does not proceed in the action chain for 3 seconds, we back up the chain by one step. This applies to step 2 as well. Step 3 gets significantly more time, though, before backing up, because it takes longer to drink than it does to grab and lift a glass. For that reasoning, I timed myself drinking water and found that 15 seconds was a safe timeout value for this. Again, 4 and 5 do not get this applied since the water is already consumed. 

The final update__Data methods are as follows: 

```
fun updateRotationData(yaw: Float, pitch: Float, roll: Float) {
        // How close to the exact should the values be? Roll is more variable than pitch in this case.
        var pitchTolerance = 0.3f
        var rollTolerance = 0.5f

        // Hand on drink, on level surface:
        if ((pitch >= 1.5f - pitchTolerance && pitch <= 1.5f + pitchTolerance) || (pitch >= -1.5f - pitchTolerance && pitch <= -1.5f + pitchTolerance)) {
            if (roll >= 0f - rollTolerance && roll <= 0f + rollTolerance) {

                // Grabbing drink
                if (_glassObtained.value == false) {
                    _glassObtained.postValue(true)
                    startTime = SystemClock.elapsedRealtime()
                    println("Glass Obtained")
                }

                // Releasing drink after drinking
                if (_glassLowered.value == true) {
                    _finishedDrinking.postValue(true)
                    _glassObtained.postValue(false)
                    _glassRaised.postValue(false)
                    _glassEmpty.postValue(false)
                    _glassLowered.postValue(false)

                    notifyOfConfirmation()

                    println("Finished Drink")
                }
            }
        }

        // Variability switches, now that the movement is perpendicular.
        pitchTolerance = 0.5f
        rollTolerance = 0.3f

        // Pouring drink into mouth (Drink perpendicular now)
        if (_glassRaised.value == true && ((roll >= 1.5f - rollTolerance && roll <= 1.5f + rollTolerance) || (roll >= -1.5f - rollTolerance && roll <= -1.5f + rollTolerance))) {
            if (pitch >= 0f - pitchTolerance && pitch <= 0f + pitchTolerance) {
                _glassEmpty.postValue(true)
            }
        }

        // If the timer has expired (3 seconds since glass grabbed) reset glassRaised.
        if (_glassObtained.value == true && _glassRaised.value == true && _glassEmpty.value == false && SystemClock.elapsedRealtime() - startTime >= 3000) {
            _glassRaised.postValue(false)
            startTime = SystemClock.elapsedRealtime()
        }

        _rotationData.value = Triple(yaw, pitch, roll)
    }
```
```
    fun updateAccelerometerData(x: Float, y: Float, z: Float) {
        if (y >= 1.0f) {
            // After getting the drink, lift it
            if (_glassObtained.value == true) {
                startTime = SystemClock.elapsedRealtime() // Reset clock.
                _glassRaised.postValue(true)
            }
        } else if (y <= -1.0f) {
            // After drinking, lower the glass
            if (_glassEmpty.value == true) {
                _glassLowered.postValue(true)
            }

            // Undo drink if lowered before drank.
            if (_glassObtained.value == true && _glassRaised.value == true && _glassEmpty.value == false) {
                _glassRaised.postValue(false)
                _glassObtained.postValue(false)
            }
        }

        // If the timer has expired (3 seconds since glass grabbed) reset glassObtained.
        if (_glassObtained.value == true && _glassRaised.value == false && SystemClock.elapsedRealtime() - startTime >= 3000) {
            _glassObtained.postValue(false)
        // Timing on Glass Empty is generally going to be higher, since more time is spent drinking than raising or lowering the glass. Per my testing, 15 seconds is a safe value for a large drink.
        } else if (_glassObtained.value == true && _glassRaised.value == true && _glassEmpty.value == true && _glassLowered.value == false && SystemClock.elapsedRealtime() - startTime >= 15000) {
            _glassEmpty.postValue(false)
            // Consequently, if spending longer than 15 seconds on glass empty, likely that it wasn't actually water, so reset everything.
            _glassRaised.postValue(false)
            _glassObtained.postValue(false)
        }

        _accelerometerData.value = Triple(x, y, z)
    }
```

(StartTime is declared above as ```var startTime: Long = 0```)

## 4. Save data (locally)
Now that our model is fairly good, we want to save the data inbetween sessions. Unfortunately, though, firebase is not really an option for us, since we need userIDs to access personal entries, and since we don't have authentication (would need to authenticate via phone, which is a whole other can of worms), we can't verify or consistently get userIDs. So, the next best option is storing the values locally, so posession of the watch is verification of userID and identity. Of course, this data is not very important, so regarding security, we aren't too concerned. 

To do this, we add a new ViewModel, StorageViewModel, defined as follows: 
```
class StorageViewModel(application: Application) : AndroidViewModel(application) {
    val sharedPreferences = application.getSharedPreferences("myPrefs", Context.MODE_PRIVATE)

    fun storeInt(key: String, value: Int) {
        val editor = sharedPreferences.edit()
        editor.putInt(key, value)
        editor.apply()
    }

    fun getInt(key: String, defaultValue: Int = 0): Int {
        return sharedPreferences.getInt(key, defaultValue)
    }
}
```

With this, then, as long as we have the StorageViewModel, we can insert values, and as long as we call from the same key, we can get the same value later. Unlike the WaterViewModel, this ViewModel will only be used by a ViewModel, so we use the following code to get it in WaterViewModel: ```val stvm: StorageViewModel by lazy { StorageViewModel(application) }```. Lazy {} specifies that it will only load it if it is not loaded yet, which gives us a layer of safety. Besides that, we're only using this viewModel separately to keep the WaterViewModel clean, and no values are actually getting stored there, so it isn't a big deal if a copy *does* get made. 
Now, within increment(), we add the following code to ensure the data is always up to date:
``` 
viewModelScope.launch(Dispatchers.IO) {
    stvm.storeInt("drank", _drank.value!!)
}
```

Then, a similar set of code within init {}, to ensure the most up-to-date values are always used:
```
viewModelScope.launch(Dispatchers.IO) {
    _drank.postValue(stvm.getInt("drank", 0))
}
```

## 5. Popup/notification
Now that the important data is stored, we want to get user input for the 'automatic' drinking detections, since the model is only *good*, not *perfect*. So, we want some sort of popup/notification/dialog box. The internet was less than helpful here, offerring up deprecated code for this, but Gemini was able to help more. In API 31, Material3 was added, which allows us to use AlertDialog's, which is what I used. These require a lot of instructions to be built correctly, so I'll just give the code snippet and then a walkthrough.

```
@Composable
@RequiresApi(Build.VERSION_CODES.S) //API 31
fun ShowConfirmationDialog(context: Context, vm: WaterViewModel) {
    AlertDialog.Builder(context)
        .setTitle("Confirm Increment")
        .setMessage("Are you sure you want to increment the counter?")
        .setPositiveButton("Yes") { _, _ ->
            vm.autoIncrement() // Increment the counter
        }
        .setNegativeButton("No") {dialog, _ ->
            dialog.dismiss()
            vm.reset()
        }
        .show()
}
```

First, you need a Builder, which is generated by the first line, ```AlertDialog.Builder(context)```. Then, from this builder, you can customize the box, setting a title, message, positive and negative buttons. We don't really care about the arguments passed into the lambdas for the buttons, aside from the ability to dismiss the dialog box, so we just ignore those, and call a reset or increment in the ViewModel.

By adding a condition hinging on the completion of step 5 of the detection model to display the dialog, this step is complete:
```
if (finishedDrinking == true) {
    ShowConfirmationDialog(context = LocalContext.current, vm = vm)
}
```

![image](https://github.com/user-attachments/assets/580777f8-fcd6-47fb-a3d2-afff62e432a3)


## 6. Vibration to notify of dialog
Just for the fun factor and to polish up the app, we want the watch to vibrate when the dialog box appears, so the user knows it detected a drinking. Similarly to the AlertDialog, this mainly had deprecated code on the internet, but the modern usage is fairly similar to the sensors. You need a vibrator manager and a vibrator:
```
private val vibratorManager = application.getSystemService(Context.VIBRATOR_MANAGER_SERVICE) as VibratorManager
private val vibrator = vibratorManager.defaultVibrator
```
Then, we call a function at the same time step 5's associated boolean is set to true:
```
fun notifyOfConfirmation() {
    val timings = longArrayOf(0, 50, 0, 50) // Off, vibrate, off, vibrate
    val amplitudes = intArrayOf(0, 255, 0, 255) // Strength of vibration
    val vibrationEffect = VibrationEffect.createWaveform(timings, amplitudes, -1) // Repeat indefinitely
    vibrator.vibrate(vibrationEffect)
}
```
Then, you can customize this however you wish, but I'm content with two full power vibrations (with a 100 ms break between) for notification.
## 7. Daily reset
Finally, in true health fashion, the drank value shouldn't persist too long. We only want it to last one day, and then reset. So, we store the current date locally as well, adding the following to the StorageViewModel:

```
fun storeLong(key: String, value: Long) {
    val editor = sharedPreferences.edit()
    editor.putLong(key, value)
    editor.apply()
}

fun getLong(key: String, defaultValue: Long = 0): Long {
    return sharedPreferences.getLong(key, defaultValue)
}
```


Then, within init {}, the following method will be called, to check whether the day has changed:
```
fun checkDay() {
    val today = LocalDate.now()
    val lastDay = stvm.getLong("lastDay", 0)
    val lastDayDate = LocalDate.ofEpochDay(lastDay)
    if (today.isAfter(lastDayDate)) {
        stvm.storeInt("drank", 0)
        stvm.storeLong("lastDay", today.toEpochDay())
    }
}
```
(This also stores the current date)

# Further Discussion/Conclusions
In summary, sensors are a lot more finicky than expected and watches have very little functionality in regards to authentication. I started by making a basic counter, added sensors, refined the sensors, stored the value locally, included a popup to verify drinking, and some polish items such as vibration and a daily reset.
Chances are that you could use different sensors, and perhaps get more accurate results, or if you have a way to export the constantly generated sensor values from a physical watch, you could model it better. Also, Android does have ways to do [authentication](https://developer.android.com/training/wearables/apps/auth-wear), [sync data from the phone to the watch](https://developer.android.com/training/wearables/data/sync), and even [let the app work in the background](https://developer.android.com/training/wearables/always-on), but with the limited time I had, I filled out what project requirements I could.

![image](https://github.com/user-attachments/assets/4df2b007-4bd7-432a-a204-d68983a0987d)

The Repo:
https://github.com/Zeratini/CIS357---Semester-Project 

# See Also Section
My biggest helper in this project was the integrated Gemini, by which I was able to ask questions where the internet was not helpful. It was especially helpful with the occasional error, or redefining words that were confusing, like the difference between Context and Application (there wasn't really a big difference that I could find). 
Aside from that, the [Android Developer Wiki for Wear OS](https://developer.android.com/training/wearables) helped a ton. 
I also used [Google's Material Design Icons](https://fonts.google.com/icons?selected=Material+Symbols+Outlined:close:FILL@0;wght@400;GRAD@0;opsz@24&icon.size=24&icon.color=%23000000).
Most links are already in the tutorial, but heres a [link to the sensors page again.](https://developer.android.com/develop/sensors-and-location/sensors/sensors_motion)
Also, this is a link to a google doc with the main difficulties I had, as well as my development plan and dropped ideas: [Google Doc](https://docs.google.com/document/d/1Jn7giByKEuOAyPRFBLiQGenOIiFH2U0JYjYeF04vC0A/edit?usp=sharing) 

Finally, this last link wasn't very helpful at all, but it can be a useful resource: [Wear OS Samples](https://github.com/android/wear-os-samples)
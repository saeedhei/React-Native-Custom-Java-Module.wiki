If you go to my repository I made and download the three files in it, and place them inside of your React Native project at this path, "yourprojectname/android/app/src/main/java/com/yourprojectname/", I can almost guarantee that it will work.

Once you put those into that directory, just open up the file "MainApplication.java" and inside this method, make sure you insert the AlarmManagerPackage I created. When I refer to "insert", I literally mean you only need to add one line of code. It should look like this when you are done,
`@Override`
    `protected List<ReactPackage> getPackages() {`
      `return Arrays.<ReactPackage>asList(`
          `new MainReactPackage(),`
          `new AlarmManagerPackage()`
      `);`
    `}`
Almost done, but make absolutely sure that inside of the "AlarmManagerModule.java", and "AlarmManagerPackage.java", that you look at the very top of each file, and make sure you are calling out the package name. For ease of use, I left this code commented out at the top of each file, you need to uncomment it, and make sure it references your apps package name.

Then, inside your React Native app, in whatever component you want, you can do something like this,
`import { NativeModules } from 'react-native';`
`const AlarmManager = NativeModules.AlarmManager`
Then somewhere in your code, try to make a call like this,
`AlarmManager(6, 30, 1)`
This would set an exact one-time alarm to run at 6:30 am. The third parameter, is just an integer native AlarmManager needs to use as an id for scheduling the alarm. In my app, I have a function that generates a unique id number for me everytime, so is pretty much always unique. For this example though, it will work.

Keep in mind, you need to think in terms of military time, and if you try to set an alarm say for 4:30 PM, you need to do this,
`AlarmManager(16, 30, 1)`
Just make sure you restart your app, as RN won't know about these new files until you do. It will allow you to schedule one time alarms with Android's native AlarmManager, which is way better than wasting your time with crappy Javascript timers.

Obviously my example module here works on a VERY specific use case, but it should help you to understand how to interact with Android's native features. I'd be very interested in working with people to create a completely reusable module that would allow you to use all of the useful methods that the AlarmManager API provides. If it becomes useful it could be submitted as a pull request into official RN.

As you can see, even setting a basic alarm is almost a Herculean effort, so it would be awesome for a group of people to tackle this. Wouldn't it be sick to do something like,
`import { AlarmManager } from 'react-native'`
`AlarmManager.setExact(12, 45, 2)`
`AlarmManager.setInexactRepeating(12, 45, 5)`
Let me know if I can help in anyway. For more info on AlarmManager, you can visit Android docs [Here](https://developer.android.com/reference/android/app/AlarmManager.html) .
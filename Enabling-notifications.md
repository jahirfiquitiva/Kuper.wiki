**This feature is completely optional. If you don't want to implement this, you can just ignore the content of this page.**

> **Note**  
> OneSignal collects some data, and this should be reflected in the “Data safety” section of your app’s Play Store listing. In the Play Console, declare that your app collects data of the “Device or other IDs” type. See [the OneSignal documentation](https://documentation.onesignal.com/docs/google-play-data-safety-requirements) and [the Play Console documentation](https://support.google.com/googleplay/android-developer/answer/10787469) for more information.

### Steps:
1. Create an account on [OneSignal](https://onesignal.com/).
2. Generate the required API keys following [this tutorial](https://documentation.onesignal.com/docs/generate-a-google-server-api-key).
3. Open this file: `app/build.gradle`
4. Just so you know, the comment marks are these: `/*` and `*/` and `//`
5. Do **NOT** sync gradle until you reach step 8. This is important.
6. Check these lines and remove the comments in them:
    - [#2](https://github.com/jahirfiquitiva/Kuper/blob/sample/app/build.gradle#L2)
    - [#16](https://github.com/jahirfiquitiva/Kuper/blob/sample/app/build.gradle#L16)
    - [#105](https://github.com/jahirfiquitiva/Kuper/blob/master/app/build.gradle#L105)

    **Careful!** When you remove lines, the lines numbers will change, but you can easily find them by the comment marks.

7. Open the file `buildSrc/src/main/java/OneSignal.kt`
    - `appId` at line [#4](https://github.com/jahirfiquitiva/Kuper/blob/sample/buildSrc/src/main/java/OneSignal.kt#L4). Put the key OneSignal gives to you.
    - `googleProjectNumber` at line [#5](https://github.com/jahirfiquitiva/Kuper/blob/sample/buildSrc/src/main/java/OneSignal.kt#L5). Put the key Firebase gives to you.
8. *You can now sync gradle*

9. Go to this file: `app/src/main/kotlin/your/package/name/NotificationServiceExtension.kt` and remove the comment marks at lines `3` and `29`.
10. Go to this file: `app/src/main/kotlin/your/package/name/MyApplication.kt` and remove the comment marks at lines `6`, `7`, `8`, `14` and `26`.
10. Go to this file: `app/src/main/AndroidManifest.xml` and remove the comment marks at lines `114`, `115` and `118`.

10. Clean and rebuild your project.

11. Run your app and test notifications from OneSignal's console.

12. If you want to change your notifications icon, just create a Vector Drawable XML icon and put it inside this folder: 
`app/src/main/res/drawable` with the name `ic_notification.xml`.
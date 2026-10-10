## How to update?


Updating is usually easy, but some times, it requires a few extra steps. 

#### First

Upgrade the Kuper library version.

To do it, go to the `buildSrc/src/main/java/Versions.kt` file.

Then look for these lines:
```kotlin
const val kuper = "x.x.x"
```

Update the version code with the latest, which currently is:  ![](https://img.shields.io/github/v/release/jahirfiquitiva/Kuper?label=%20)  (ignore the `v` character)

#### Next

The following steps are to apply some more specific or complex changes that are required every now and then to keep the apps completely up to date.

This might be a bit overwhelming at first, but once you get used to it, it will become easier.

The first thing you need to do, is check what version of Kuper are you currently using and which one is the latest.

Let's say you are currently at version `2.3.0` and the latest is `2.3.7`.

You **must** go version by version like: `2.3.1`, then `2.3.2`, then `2.3.3`, and so forth, until you get to `2.3.7`.

If you don't see a version listed below, for example `2.3.1`, then it means no additional changes are required for that specific version, and you can move on with the next one, which would be `2.3.2`. 

Check below for the [additional required changes](https://github.com/jahirfiquitiva/Kuper/wiki/How-to-update#additional-required-changes). They usually have a link to a commit or a comparison, that looks like the following:

<img src="https://github.com/jahirfiquitiva/Blueprint/assets/10360816/f4045830-7545-4089-9dd8-056cdb07275c" width="720" />
<br/><br/>

Some things to note:
- Red means code that was removed.
- Green means code that was added.
- Always, the whole line will be highlighted, but it doesn't mean the whole line was removed/added. And you might find small parts of the code in a line being highlighted with a darker color.


If you still need help, you can always join the [discord server](https://discordapp.com/invite/78h7xgj) and ask any questions you have or ask for help.


------

### Additional required changes:

### v 2.7.0

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/8008f9bee6b260a9a02b90c188003728525976be)

### v 2.6.1

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/1b073f97c2badf82ce2c57f3b90de0952f6e3282)

### v 2.6.0

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/602a0aedbddb28a1b343222fc3344fce69faa4f1)

### v 2.5.4

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/36d5f768023161b32073655646d844ab107fa77c)

### v 2.5.3

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/e9a20f9b8b0e00ddfafe17344ff0f23013d6e3a5)

### v 2.5.2

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/2f152e73e4317a34359a4ddecf125de6ffa996c9)

### v 2.5.1

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/e110bfc61f320f080081a5e6165663be078d102b)

### v 2.5.0

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/12d984ca068b20a1c9165d26c959fabf4583dac9)

### v 2.4.9

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/e9a9b27718f4b95d8fe140dd5e1dde57dc0ca319)

### v 2.4.7

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/efe74ec045a86a32954446a1e2d5cd0a72cb0012)

### v 2.4.6

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/72c61d053c0125c701f8e7efd1357b7c9f19ac7c)

### v 2.4.5

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/84d680e2b4dcee17cf7ad1d0f2fb31d9bfce67aa)

### v2.4.2

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/85f430c9be72f8f621315fff602918770e4a21e9)

### v2.4.1

Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/6f74e05217a8793bb1a4afb34b5679e826886ee4).

And make sure to update the Gradle configuration in Android Studio like this:

<img width="512" src="https://user-images.githubusercontent.com/10360816/219970595-19f72a5d-8b5f-4c98-b7f6-502be994ca18.png" />

#### v2.4.0
Apply the changes from [this commit](https://github.com/jahirfiquitiva/Kuper/commit/ae03b764ca810ccc348da0358ca2d9343a5d7aa2).

#### v2.3.8
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/c89da8b2e84ca83b27d748068cc40a9b77547a3c)

#### v2.3.6
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/56476cd9f1869793e4683c7a2180f421331733e2)

#### v2.3.5
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/97fc755ecc64785098d047979229a023e99a46dc)

#### v2.3.4
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/7109cea3cc155c0da30e3cf8c2ce4dba7ae44156)

#### v2.3.3
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/f7edff0d26af543acdce90bea89f358ef806de6b)

#### v2.3.2
Check the changes in [this comparison](https://github.com/jahirfiquitiva/Kuper/compare/d9c52bc8928840287a6ce3b215b4fd3c0c617b2e...9c8151139c0ab34966559d49bf05aa3c9921ecc1)

#### v2.2.8
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/f3f2c8e2b31ebc8d3ec9f8a8691b3452db8353b5)

#### v2.2.5
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/e8ca979f42ea80b6909aeb7560b23d48c7c3be3d)

#### v2.2.4
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/0a2222293b126acc84b7e7eb07a9bb398bea593d)

#### v2.2.3
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/cf669fef6345a541b15728bb8898a1f160a1a5db) and [this commit](https://github.com/jahirfiquitiva/Kuper/commit/bc06f9565210b9a9cfcd6a588012d117e4b34fd8)

#### v2.2.1
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/4960649c47ae8810fccc15ee096e46785169e708) and [this commit](https://github.com/jahirfiquitiva/Kuper/commit/973fac3d93d78b24fc21dda14fba5330befc7016)

#### v2.1.6
You can now change [snackbars](https://material.io/components/snackbars) colors. Be sure to set them up in [`colors.xml` file](https://github.com/jahirfiquitiva/Kuper/blob/sample/app/src/main/res/values/colors.xml)

#### v2.1.3
If you want to customize your app even more that you already can, you might want to apply the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/f9818088816a33d620c00c9f9d86efc0ad88d227)

#### v2.0.8
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/95ac34452e2c9f452d03c499224cd08a94d35642)

#### v2.0.7
The `frames_setup.xml` file was split in 2 and the new `dashboard_setup.xml` has been created. Be sure to set them up.

#### v2.0.0 and newer
The dashboard was rewritten from scratch. Read the wiki for any changes.

#### v1.7.1
Add [this line](https://github.com/jahirfiquitiva/Kuper/blob/sample/app/src/main/AndroidManifest.xml#L34) to the app's `AndroidManifest.xml`

#### v1.7.0
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/cf33de8d8500e876727b0f5e3709d035be15cf1b)

#### v1.6.3
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/f6f508974f4d89443dae7f86d9754d10b2c4a38e)

#### v1.6 and newer
Check and apply the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/cec6049787769e855d7e5a1a093a6566432f13b2).

Then delete the folder `.idea/libraries/` and all `build` folders, and then restart Android Studio using the `Invalidate Caches and Restart` option.

#### v1.4.9
Check the changes in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/2132fd6c3b0129146c2e6662b92072dc190fd04a).

#### v1.4.6
Update the [`app/build.gradle`](https://github.com/jahirfiquitiva/Kuper/blob/sample/app/build.gradle) and [`dependencies.gradle`](https://github.com/jahirfiquitiva/Kuper/blob/sample/dependencies.gradle) files.

#### v1.4.4
Update the [`app/build.gradle`](https://github.com/jahirfiquitiva/Kuper/blob/sample/app/build.gradle) and [`dependencies.gradle`](https://github.com/jahirfiquitiva/Kuper/blob/sample/dependencies.gradle) files.

#### v1.4.2
Easy as doing the same changes in the files that this [commit](https://github.com/jahirfiquitiva/Kuper/commit/ffd1877c29697a4c6cb20f2c2eacae3c6dc2c2db) shows.

#### v1.3.8
Easy as doing the same changes in the files that this [commit](https://github.com/jahirfiquitiva/Kuper/commit/694da51c080262c1e9e534b9a295b6c278856afe) shows.

#### v1.3.6
Easy as doing the same changes in the files that this [commit](https://github.com/jahirfiquitiva/Kuper/commit/cea43ea8f922c34f27d17ba502c8e79e1adeeb90) shows.

#### v1.3.1 to v1.3.3
Easy as doing the same changes in the files that this [commit](https://github.com/jahirfiquitiva/Kuper/commit/495df2cad0c17debf4d33d5d884a0c211e60fe78) shows. Basically just some minor version updates.

#### v1.2.7
1. Update your build.gradle to match the new [`app/build.gradle` file](https://github.com/jahirfiquitiva/Kuper/blob/sample/app/build.gradle)
2. Update the proguard files:
    * [`proguard-android-optimize.txt`](https://github.com/jahirfiquitiva/Kuper/blob/sample/app/proguard-android-optimize.txt)
    * [`proguard-rules.pro`](https://github.com/jahirfiquitiva/Kuper/blob/sample/app/proguard-rules.pro)
3. Changelog support has been added. Check how to set it up [here](https://github.com/jahirfiquitiva/Kuper/wiki/Setting-app's-changelog).

#### v1.1.5

1. OneSignal plugin version is now explicitly defined due to some issues. Check the new `app/build.gradle` file [here](https://github.com/jahirfiquitiva/Kuper/blob/sample/app/build.gradle#L19).

2. Notifications are enabled by default now, if you don't want them to be enabled you can easily set this config to `false` in `app/src/main/res/values/frames_configs.xml`:

```xml
<!-- Do you want notifications to be enabled for all your users?
-       True means yes
-       False means no
-->
<bool name="notifications_enabled_by_default">true</bool>
```

#### v1.1.0 and newer
1. Many things in the project changed, but it's all for good. Please kindly [check my last commit](https://github.com/jahirfiquitiva/Kuper/commit/96e8cdfde809fc3795073eff8584f6c865fca741) and apply these changes to your project :)

2. Firebase is *not* used for notifications anymore. Start using OneSignal which is easier to setup. [Tutorial available in wiki.](https://github.com/jahirfiquitiva/Kuper/wiki/Enabling-notifications)

#### v1.0.8

Basically just do what I did in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/b40e66dcbdd41f6871a128c4efade75f9498b657) 😅 

#### v1.0.6

Update these files:
- `app/build.gradle`
- `app/proguard-rules.pro`

Their content changed to fix some issues.

#### v1.0.4

Some things changed in `AndroidManifest.xml`. Apply those changes in your projects too. Check what changed [here](https://github.com/jahirfiquitiva/Kuper/commit/2edaaeed8c9aaba7dc066878166ae4e43521d684)
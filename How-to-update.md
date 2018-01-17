## How to update?

Updating is pretty easy. You just need to upgrade Frames library version.

To do it, go to the `build.gradle` file inside `app` folder.

Then look for these lines:
```gradle
implementation('me.jahirfiquitiva:Kuper:{latest version}@aar') {
    transitive = true
}
```

Replace `{latest version}` with the last version code from [![JitPack](https://jitpack.io/v/jahirfiquitiva/Kuper.svg)](https://jitpack.io/#jahirfiquitiva/Kuper)

Continue reading just in case bigger changes are required ;)


------

### Release Notes:
Whenever a new release is available **and** it requires extra changes for your setup, this is the section where they will be mentioned.


Check if you have done the required changes for the newest versions and do them if you haven't.

#### v 1.1.0 and up:
1. Many things in the project changed, but it's all for good. Please kindly [check my last commit](https://github.com/jahirfiquitiva/Frames/commit/5ce5639f176dffc7b31d9102a6d21ed2632f9c0e) and apply these changes to your project :)

2. Firebase is *not* used for notifications anymore. Start using OneSignal which is easier to setup. [Tutorial available in wiki.](https://github.com/jahirfiquitiva/Kuper/wiki/Enabling-notifications)

#### v 1.0.8

Basically just do what I did in [this commit](https://github.com/jahirfiquitiva/Kuper/commit/b40e66dcbdd41f6871a128c4efade75f9498b657) 😅 

#### v 1.0.6

Update these files:
- `app/build.gradle`
- `app/proguard-rules.pro`

Their content changed to fix some issues.

#### v 1.0.4

Some things changed in `AndroidManifest.xml`. Apply those changes in your projects too. Check what changed [here](https://github.com/jahirfiquitiva/Kuper/commit/2edaaeed8c9aaba7dc066878166ae4e43521d684)
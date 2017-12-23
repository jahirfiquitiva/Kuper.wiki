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

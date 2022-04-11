## Importing the project to Android Studio

**First of all install Android Studio Kotlin plugin**
1. Go to File->Settings->Plugins->Install plugin
2. Search for Kotlin plugin
3. Install it
4. Restart Android Studio when install finished

**How to import Kuper project into Android Studio**
- Download the project from Github Page by using `clone or download` button located under `code` tab. Or just click [this link](https://github.com/jahirfiquitiva/Kuper/archive/sample.zip)
- Unzip the master project and put into desired directory.
- Open Android Studio and open previously downloaded project using 'Open an existing Android Studio project' option.

## Changing the app's package.

- Expand following directories `/app/src/kotlin`.
- Right click on `kotlin` directory.
- Choose `new > package`.
- Enter your package name into the window eg. `com.package.name`.
- From expanded default package directory `dev/jahir/kuper/app` select all `*.kt` files and cut them (using ctrl+x).
- Paste these files into your own package directory.
- Delete default (now empty) package directory.

> **Note**  
> In case of issues, select _File_ → _Invalidate Caches_, check _Clear file system cache and local history_, and click _Invalidate and Restart_.
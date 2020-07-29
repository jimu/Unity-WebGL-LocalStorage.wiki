Welcome to the Unity-WebGL-LocalStorage wiki!


# Reference Links
* [ultimatecourses: Storing data in the browser with the HTML5 localStorage API](https://ultimatecourses.com/blog/storing-data-in-the-browser-with-the-html5-local-storage-api) - A brief tutorial introducing and implementing HTML 5 localstorage using javascript and HTML
* [Newgrounds](https://www.newgrounds.com/bbs/topic/1391231/4#bbspost26474059_post_text): A forum post describing the limitations of Unity's PlayerPrefs implementation.  Updating a Unity app on any particular hosting service may change the identity of your app and thus unable to access PlayerPrefs stored by the previous versions.  The topic includes a link to a solution that does not seem to work.  It wraps the PlayerPrefs class and replaces it in WebGL builds with an implementation that uses standard file handling functions to read and write to "/idbfs/a_pathname/a_filename".   It makes no use of js plugins, and the saved data does not persist even when simply refreshing the browser window.  
It's not clear to me how idbfs is even related to localstorage.  When used the editor, it actually creates a folder "idbfs" in the root directory of the local hard drive.
* [robertwahler/FileIO.jslib](https://gist.github.com/robertwahler/b3110b3077b72b4c56199668f74978a0) - "UnityEngine.PlayerPrefs wrapper for WebGL LocalStorage"  
This is a gist consisting of two files: `FileIO.jslib`, and `PlayerPrefs.cs`.   It seems to be exactly what I wanted and runs without issue in the editor, but attempting to compile a WebGL build causes it to error out on this code: `[DllImport("__Internal")]`

# Todo
- [ ] learn how `idbfs` is related to `localstorage`
- [ ] learn what `[DllImport("__Internal")]` is supposed to do

# DllImport
## [Stackoverflow - “[DllImport(”__Internal“)]” - what does the “__Internal” mean?](https://stackoverflow.com/questions/38584361/dllimport-internal-what-does-the-internal-mean)
It is specific to Mono, tells it to look for the function in your own program instead of another DLL. I think also required to get your app certified by Apple. Explained pretty well in the docs.
## [Why DllImport doesnt work with “__Internal”?](https://stackoverflow.com/questions/15643549/why-dllimport-doesnt-work-with-internal)
> You can use this on both windows and linux:
> 
> [DllImport ("mys")]
> The appropriate extension will be added according to the platform (and this works on both .NET and mono).

## [Unity Docs - Native Plugins](https://docs.unity3d.com/Manual/NativePlugins.html)
Native plug-ins
Unity has extensive support for native plug-ins
, which are libraries of native code written in C, C++, Objective-C, etc. Plug-ins allow your game code (written in C#) to call functions from these libraries. This feature allows Unity to integrate with middleware libraries or existing C/C++ game code.

In order to use a native plug-in
 you firstly need to write functions in a C-based language to access whatever features you need and compile them into a library. In Unity, you will also need to create a C# script which calls functions in the native library.

The native plug-in should provide a simple C interface which the C# script then exposes to other user scripts
. It is also possible for Unity to call functions exported by the native plug-in when certain low-level rendering
 events happen (for example, when a graphics device is created), see the Native plug-in interface page for details.
You can create middleware pipelines that can pass an instance of "something" (whatever type of object you want it to be) to each subsequent class until it's final state can be acted upon.  An example of using this functionality with VueRouter is provided in the Laravel Preset Package.

There are two implementations available: 
1) The Kernel class provided by the "AppServiceProvider".
2) The Pipeline class which is used by the Kernel but can be used seperately.

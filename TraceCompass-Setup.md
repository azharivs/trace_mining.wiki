Please refer to [this page](http://wiki.eclipse.org/Trace_Compass/Development_Environment_Setup) for a detailed description of what you need to do to compile tracecompass from source. You will have to do this if you want to use many of its new features including the VM analysis which are part of the incubator. However, I will post some of my experiences with the set up in the following:

* Make sure you `git pull` regularly from both the `tracecompass` and `tracecompass-incubator` repositories as they are changed frequently and need to be in sync for your code to compile correctly.

* If you get many `deprecated` errors then switch this to warning in your eclipse environment
 
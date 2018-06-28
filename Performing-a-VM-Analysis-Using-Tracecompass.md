# Running the VM Analysis Plugin

In eclipse run the plugin related to VM analysis:
`org.eclipse.tracecompass.incubator.virtual.machine.analysis.core`
Right clicking on it in the `Package Explorer` and select `Run As` then `Eclipse Application'. This will open up a new eclipse application with this plugin running. 

# Adding VM Trace Files

Select `New Tracing Project` from the File menu or the button on the top toolbar. Then Import Traces into it.
Once the trace files are loaded you need to right click on the `Traces` from the Project Explorer side pane and select Open as Experiment -> Virtual Machine Experiment (Incubator).
This will open an experiment in the Project Explorer side pane above the Tracing folder.

Next you can do any number of things:
* Open different views
* Synchronize host and guest traces
* Import XML analysis


Welcome to the DebuggerUtility.Instance.Visualizer wiki!

 This was a utility created years ago to capture the state of an object into an xml, store it away and load it later on maybe from another machine. The aim was to share WCF request/response objects in a human readable form and aid in troubleshooting/recreating various error scenarios that tend to happen only on certain workstations. Needless to say that I found it immensely useful when debugging several critical issues.
 As we progress in time .net WebApis poses some of these challenges, I think being able to capture object states at various points as JSON would be good addition to the utility. 

 The original article was published in Code project and is available at the following url: https://www.codeproject.com/Articles/584061/Capture-object-state-with-visualizers. 

 Several times the WebApi responses are lists of objects that are serializable to JSON. The JSON Visualizer supportes Lists<T> and Dictionary<K,T> out of the box without having to attribute the Types. It also supports DataTable to JSON conversion.
 Another interesting aspect about JSON serialization is that unlike Xml serialization the objects need not be attributed 'Serializable', which leads to a seamless integration with the Visualizer.

 It might also be useful to consider developing a csv visualizer capable of converting a List<T> or a DataTable into csv, where the top level property names of T would be the csv header and the corresponding values becomes the rows.
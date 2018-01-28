Welcome to the DebuggerUtility.Instance.Visualizer wiki!

 This was a utility created years ago to capture the state of an object into an xml, store it away and load it later on maybe from another machine. The aim was to share WCF request/response objects in a human readable form and aid in troubleshooting/recreating various error scenarios that tend to happen only on certain workstations. Needless to say that I found it immensely useful when debugging several critical issues.
 As we progress in time .net WebApis poses some of these challenges, I think being able to capture object states at various points as JSON would be good addition to the utility. 

 The original article was published in Code project and is available at the following url: https://www.codeproject.com/Articles/584061/Capture-object-state-with-visualizers. 

 Several times the WebApi responses are lists of objects that are completely serializable to JSON. The JSON Visualizer supportes Lists<T> and Dictionary<K,T> out of the box without having to attribute the Types.
 Another Interesting aspect with JSON serialization is that unlike Xml serialization the objects need not be attributed 'Serializable', which provides a seemless integration with the Visualizer.
 Another stuff that might be helpful is to have a csv visualizer that could convert List<T> into a csv format, where the properties of T becomes the csv header and the corresponding values becomes the rows.
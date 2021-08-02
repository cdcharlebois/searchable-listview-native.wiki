# Migration to Mendix 9

In Mendix 9, this widget is no longer needed, since the performance of filter nanoflows has been greatly improved. To migrate from FilterView to using filter nanoflows, keep your helper object and context, but replace the FilterView widget with a listview, sourced by nanoflow.

![Migration Example](https://github.com/cdcharlebois/searchable-listview-native/blob/main/README.assets/migration.png?raw=true)

In the data source nanoflow, include a **filter nanoflow** for each filter condition. A **filter nanoflow** is a nanoflow that receives a list of objects, and modifies the list to remove the filtered-out items.

In this way, multiple filters can be applied, each reducing the size of the resulting list.
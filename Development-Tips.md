# Development Tips

## Eclipse and Maven Plugin Dependencies

Eclipse is not able to invoke all the many Maven tasks that Drill uses. There is a two-part workaround.

* [Ignore those tasks in Eclipse](http://stackoverflow.com/a/27430618).
* Invoke a command-line Maven build if any of the tasks must be invoked.

To ignore unsupported Maven plugins in Eclipse:

> In eclipse Luna 4.4.0, you can chose to ignore this error in preferences
>
> Eclipse > Preferences > Maven > Errors/Warnings > Plugin executiuon not covered by lifecycle configuration. Select Ignore / Warning / Error as you wish.
>
> This is a cleaner way, as it doesn't modify your pom.xml.
> 
> You will need to do a Maven > "Update project" to fix the same error in any other project as well.

It appears that certain projects contain known issues:

* `drill-storage-hive-core` refers to unknown packages.
* `drill-kudu-storage` refers to unknown classes.

Simply closing these projects in Eclipse seems to be fine when working on the core Drill.

Doing the above removes the all the red error indicators from your Drill projects in Eclipse.
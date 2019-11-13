
## Create the Project

Choose a name for your project. Let's call ours "example". Storage plugins typically go in the `contrib` module, in a subdirectory named `storage-example`.

To create the project in Eclipse:

* Select the `drill-contrib-parent` node in the Eclipse Package Explorer.
* Choose Maven &rarr; New Maven Module Project from the context menu.
* Give your project the `storage-example` name.
* Accept the other defaults and create the project.
* Edit the resulting `pom.xml` file to add your needed dependencies. Use other storage plugins as a "cheat sheet" to see what is needed.
* Edit `drill-contrib-parent/pom.xml` to verify your module appears in the module list. Add it if missing:

```
  <modules>
    ...
    <module>storage-example</module>
    <module>data</module>
    ...
  </modules>
```
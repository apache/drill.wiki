1. Clone Drill locally.
2. Build Drill using Maven: `mvn install -DskipTests`.
2. In Eclipse, File &rarr; Import..., then Import existing Maven projects.
3. Choose your Drill root directory.
4. In `drill-java-exec`, find the `target/generated-sources` and mark it a source folder: Build Path &rarr; Use as Source Filter.
5. Do the same for the `vector` project.
6. Download the Eclipse Apache format settings]() and import them. Eclipse &rarr; Preferences, then Java, Code Style, Formatter an click Import.
7. Adjust some save settings. Eclipse &rarr; Preferences, Java, Editor, Save Actions.
  * Enable Perform the selected actions on save
  * Enable Organize imports
  * Enable additional actions
  * Click Configure... 
  * Code Organizing, enable Remove trailing whitespace
  * Code Style, enable Use modifier final where possible, but only enable Private fields.

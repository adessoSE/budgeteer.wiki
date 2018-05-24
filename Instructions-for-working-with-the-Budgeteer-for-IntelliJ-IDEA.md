Instructions for working with the Budgeteer for IntelliJ IDEA
=============================================================

1. Clone the repository

```
git clone https://github.com/thombergs/budgeteer
```

2. Import the folder as a Gradle project in IntelliJ

3. Download the Lombok plugin for IntelliJ

`File -> Settings -> Plugins -> Browse repositories -> Search for Lombok -> Install`

4. Enable Annotation processing

`Build, Execution, Deployment -> Compiler -> Annotation Processors -> Enable annotation processing`

5. In the Gradle tab, select:

`Budgeteer -> application -> bootRun`

6. Go to localhost:8080 in your browser


Notes:
------

Do not run build in IntelliJ, as there are some classes that have to be auto-generated.
If you want to build the project then run the build task in the Gradle tab.

Running Tests:
--------------

The tests require the generated classes as well.
You can run all tests by using the test task in Gradle -> verification.
If you want to run the tests from the Project View or run individual tests then
you have to tell IntelliJ to use the Gradle runner:

`File -> Settings -> Build, Execution, Deployment -> Build Tools -> Gradle -> Runner -> select the Gradle Test Runner`


Running the budgeteer with HSQLDB:
----------------------------------


Open the build.gradle file in the budgeteer-web-interface module and find the ```bootRun``` block.
Comment out the line `'-Dspring.datasource.url=jdbc:hsqldb:mem:budgeteer'`
and uncomment the line `'-Dspring.datasource.url=jdbc:hsqldb:hsql://localhost/budgeteer'`.
Now, when running the budgeteer with `bootRun` it will use HSQLDB.

Configuration for HSQLDB:

After downloading and extracting the latest version of HSQLDB,
you will find that it contains a `bin` folder.
Open the file `runServer.bat` and replace the existing text with the following:
```
cd ..\data
@java -classpath ../lib/hsqldb.jar org.hsqldb.server.Server --database.0 file:test --dbname.0 budgeteer
```

Now you can run HSQL from this file and the budgeteer as described above.

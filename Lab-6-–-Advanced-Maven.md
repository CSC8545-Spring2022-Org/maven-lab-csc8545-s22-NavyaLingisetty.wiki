Part 1
1.
configuration of checkstyle file is done in pom.xml file under plugin section 
2.
checkstyle file is located in the resources folder /src/main/resources/checkstyle-config-studio.xml
Part 2
run the checkstyle file and there are 3 violations reported there are no statements in the if-else block
and there is a ; without a statement on line 37
[WARNING] checkstyle:check violations detected but failOnViolation set to false
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  0.849 s
[INFO] Finished at: 2022-03-17T22:27:10-04:00
[INFO] ------------------------------------------------------------------------

failOnViolation set to True
[INFO] There are 3 errors reported by Checkstyle 6.18 with C:\github-repos\advanced-maven-demo-8545s22/src/main/resources/checkstyle-config-studio.xml ruleset.
[ERROR] src\main\java\edu\studio\sample\ConsoleApp.java:[27,22] (blocks) EmptyBlock: Must have at least one statement.
[ERROR] src\main\java\edu\studio\sample\ConsoleApp.java:[30,14] (blocks) EmptyBlock: Must have at least one statement.
[ERROR] src\main\java\edu\studio\sample\ConsoleApp.java:[37,9] (coding) EmptyStatement: Empty statement.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.136 s
[INFO] Finished at: 2022-03-17T22:31:12-04:00
[INFO] ------------------------------------------------------------------------

The checkstyle violations are shown in the output
The difference is when checkstyle: check is set true the build is failed
And when it is false build is successful
Checkstyle-cachefile
Checkstyle-checker
Checkstyle-result 
These files are created in the target folder
In reporting element <plugin> section of pom.xml customization can done we have seen examples of checkstyle and junit testing to be configured in project.

Each section in index.html describes the project information
Plugin management: there are four plugins in the project
Maven-antrun-plugin
Maven-assembly-plugin
Maven-dependency-plugin
Maven-release-plugin 
dependencies information
all the dependencies available in the project

project build plugins and report plugins are available under plugins project plugins
project summary describes name, groupId, ArtifactId, version type

project report:
checkstyle results are recorded with all the violations mentioned in it.
Surefire reported the SampleTest run and it was successfully run 100%
Source Xref shows the class file of ConsoleApp displays the content of the ConsoleApp.java file.
Test Source Xref shows the class file of SampleTest displaying the contents of SampleTest.java


Part 3
each phase of the maven build cycle was done and corresponding changes are reported below:
clean
![](https://user-images.githubusercontent.com/43500814/159137192-46e702eb-1f76-47ff-83d8-32e7405f722e.png)
No jar files are created in the target folder

compile
![](https://user-images.githubusercontent.com/43500814/159137249-4757b9a3-bcb5-4a07-a259-c78f9af9c45d.png)
Changes in target folder after compile phase
![](https://user-images.githubusercontent.com/43500814/159137258-c77127b4-ec9f-4847-8b4c-0a04854afe10.png)
package jar files are added to the target folder
![](https://user-images.githubusercontent.com/43500814/159137269-0722409b-9271-417f-8c43-346218beef66.png)
Changes in target folder after package phase
![](https://user-images.githubusercontent.com/43500814/159137275-5b3c75dd-6ef2-40ff-b484-3378ff68f034.png)
verify
![](https://user-images.githubusercontent.com/43500814/159137281-c2c7ab41-2b91-4434-905f-95394b066963.png)
Changes in target folder after verify phase
![](https://user-images.githubusercontent.com/43500814/159137286-ae036f3f-6ab2-48af-9cbd-09ee7a2aefe1.png)
install- in this phase every phase was build and generated the snapshot tests also surefire reports are generated.
![](https://user-images.githubusercontent.com/43500814/159137296-09c411ed-14da-40a8-8e56-a442a7518783.png)
Changes in target folder after install phase surefire generated the reports after instlling phase
![](https://user-images.githubusercontent.com/43500814/159137302-12d171e5-c56a-4572-b24e-5bdae599e17b.png)



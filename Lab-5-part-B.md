2. Maven clean
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
[INFO] Deleting C:\github-repos\maven-lab\target
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  0.240 s
[INFO] Finished at: 2022-03-16T16:25:11-04:00
[INFO] ------------------------------------------------------------------------



3. Maven Build…
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
[INFO] Deleting C:\github-repos\maven-lab\target
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory C:\github-repos\maven-lab\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to C:\github-repos\maven-lab\target\classes
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  1.185 s
[INFO] Finished at: 2022-03-16T16:28:25-04:00
[INFO] ------------------------------------------------------------------------



a) My build is successful
b) according to the output the compiled classes are in this path
C:\github-repos\maven-lab-csc8545-s22-NavyaLingisetty\target\classes
c) Source ConsoleApp class file is there in file C:\github-repos\maven-lab-csc8545-s22-NavyaLingisetty\target\classes\edu\studio\sample
test classes are not saved 
I think SampleTest.java is not compiled
I think test class files should also be saved in class file.
d)
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
[INFO] Deleting C:\github-repos\maven-lab-csc8545-s22-NavyaLingisetty\target
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory C:\github-repos\maven-lab-csc8545-s22-NavyaLingisetty\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to C:\github-repos\maven-lab-csc8545-s22-NavyaLingisetty\target\classes
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  0.930 s
[INFO] Finished at: 2022-03-08T20:51:49-05:00
[INFO] ------------------------------------------------------------------------



4.Run as Clean
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
[INFO] Deleting C:\github-repos\maven-lab\target
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  0.236 s
[INFO] Finished at: 2022-03-16T16:54:12-04:00
[INFO] ------------------------------------------------------------------------

Even after cleaning test classes are not created.
Target folder is having no class files.


5. maven test
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory C:\github-repos\maven-lab\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to C:\github-repos\maven-lab\target\classes
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory C:\github-repos\maven-lab\src\test\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to C:\github-repos\maven-lab\target\test-classes
[INFO] 
[INFO] --- maven-surefire-plugin:2.22.2:test (default-test) @ maven-lab ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running edu.studio.sample.SampleTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s - in edu.studio.sample.SampleTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  3.023 s
[INFO] Finished at: 2022-03-16T16:57:12-04:00
[INFO] ------------------------------------------------------------------------


a)SampleTest.java is compiled additionally this time, and it is located under src/test/java folder
b)Test cases were passed.
c)One test was run it is SampleTest test() which is a sample test case to check expected input and expected output.
d)Maven-resource plugin of 2.6 compiled the default-resources in src/main/java default-testResources and src/test/java 
Maven-compiler plugin 3.1 recompiled the modules, the default-compile in src/main/java and default-testCompile in src/test/java
Maven-surefire plugin 2.22.2 tests the testcases of the application

6 a. What is the final output of the package phase?
[INFO] Scanning for projects...
[INFO] 
[INFO] ------------------------< edu.studio:maven-lab >------------------------
[INFO] Building maven-lab 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---
[INFO] Deleting C:\github-repos\maven-lab\target
[INFO] 
[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory C:\github-repos\maven-lab\src\main\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to C:\github-repos\maven-lab\target\classes
[INFO] 
[INFO] --- maven-resources-plugin:2.6:testResources (default-testResources) @ maven-lab ---
[INFO] Using 'UTF-8' encoding to copy filtered resources.
[INFO] skip non existing resourceDirectory C:\github-repos\maven-lab\src\test\resources
[INFO] 
[INFO] --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ maven-lab ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to C:\github-repos\maven-lab\target\test-classes
[INFO] 
[INFO] --- maven-surefire-plugin:2.22.2:test (default-test) @ maven-lab ---
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running edu.studio.sample.SampleTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s - in edu.studio.sample.SampleTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ maven-lab ---
[INFO] Building jar: C:\github-repos\maven-lab\target\maven-lab-0.0.1-SNAPSHOT.jar
[INFO] 
[INFO] --- maven-assembly-plugin:3.2.0:single (default) @ maven-lab ---
[INFO] Building jar: C:\github-repos\maven-lab\target\maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  3.701 s
[INFO] Finished at: 2022-03-16T17:13:03-04:00
[INFO] ------------------------------------------------------------------------


b. maven-jar and maven-assembly plugin are invoked additionally to produce the output.
c. jar file contents contain the class file and pom.xml file

initially got an error while trying to open through 7zip tried to open through including jar file execution command in the run file but didn't work out. Contacted TA and got it resolved.
![](https://user-images.githubusercontent.com/43500814/158912556-e6f4f1a8-7008-40bd-8368-8f928f357eb5.png)


C:\github-repos\maven-lab\target\maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar\edu\studio\sample\ 
ConsoleApp.class
![](https://user-images.githubusercontent.com/43500814/158915676-c22c6440-ce9e-4e1a-810e-7f1927ef03d9.png)

C:\github-repos\maven-lab\target\maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar\META-INF\maven\edu.studio\maven-lab\
pom.properties
pom.xml
![](https://user-images.githubusercontent.com/43500814/158915738-d0f69f05-1f96-45df-afae-6027ae15d9fd.png)
so all the required bindings pom.xml that contains all the dependencies and class file are there in the jar file.

7. output of the jar file after executing it in command prompt
![](https://user-images.githubusercontent.com/43500814/158916387-36aac00b-868f-4546-a992-e63b7c37d697.png)



8.
In this lab it was interesting executing a jar file in the command prompt and output was displayed showing the maven dependent jar file can be executed in any command prompt with java set its classpath.

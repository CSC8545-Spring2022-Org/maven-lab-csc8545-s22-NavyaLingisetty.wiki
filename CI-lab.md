Features:
apache kafka shows information regarding the builds
status of the build 
if there are any changes that are made to the project since the last build
the console output is produced when the build is successful or failed.
the time allotted for a build to complete
![](https://user-images.githubusercontent.com/43500814/163729021-36a8d4de-7a52-4162-945a-fae3d812868a.png)

Results of tests that are executed in the project
![](https://user-images.githubusercontent.com/43500814/163729066-1e3c7e35-b207-4a4a-902d-9ab8a4d344e8.png)
apart from these, there is info regarding the workspace of the project where it shows all the folders and jar files associated with maven project.

how builds are identified?

build can be identified by the symbol green tick mark and its status is shown as stable.
if the status is shown as unstable or red cross it is build failed.

when did last build break?
last build break was 
11 hrs ago due to failing test cases
![](https://user-images.githubusercontent.com/43500814/163728656-dfc68068-c87f-48b6-8a47-e583e20c844a.png)

why did it break?

here is the example I considered the build was break due to failing in test cases.

why do you think some builds are run less frequently?

builds can be done at different times, some complete faster some take an hour to build like that, so depending on the time consumed to build a job those that take more time to build once can be run less frequently so that the resources can be released before the execution of next build is started.
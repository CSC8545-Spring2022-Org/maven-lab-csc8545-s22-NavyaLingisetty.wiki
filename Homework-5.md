Continuous Integration using Jenkins for maven-lab-5:
initially created a Jenkins job sample project public repo, tried to set up maven and JDK setting as similar to versions available locally. then added the project URL and repository URL have given my credentials for accessing the repositories (maven-lab5 was made public) and branch is ./master saved the changes and tried to build and build was failed.
![](https://user-images.githubusercontent.com/43500814/163727798-1f5a07dd-a7a3-48eb-9fb6-d3e90911ee2a.png)
![](https://user-images.githubusercontent.com/43500814/163727800-a0096280-edfd-4b24-bad0-a13580975e41.png)
next time changed ./master to ./main and now it worked. but jar files are not built.

Following the same process tried to build a Jenkin job with./main was set this time the build is successful and jar files are also built

I think in the previous case of the sample project public repo, though the build it a success the environment was not being updated due to which the target folder and contents are being created.
![](https://user-images.githubusercontent.com/43500814/163727897-abf0730a-9d33-468f-b410-3790a9b8b9b6.png)
![](https://user-images.githubusercontent.com/43500814/163727796-d6dbb06f-add9-40e8-8429-c66f92e3ef0b.png)
In Jenkin Job the jar files are created and tried to locate the file in file explorer and run the jar in command prompt followed by output "Hello Maven
" screenshots of the same are attached as below.

![](https://user-images.githubusercontent.com/43500814/163727797-ecec8a96-1922-4f4e-8345-301ab212d733.png)

I have chosen to poll the build 30 mins after a commit is made and modified the display message and commit the change and after 30 mins it was built successfully

![](https://user-images.githubusercontent.com/43500814/163825791-9099069f-8922-47aa-8c1d-9971fc18209f.png)
![](https://user-images.githubusercontent.com/43500814/163826463-470f36bb-4c89-448e-8c31-ffae7c92d8b0.png)




I have set the build for every 2 mins initially and it was failing this might be because the initial build was using resources but I changed it to build periodically for 30 mins and it was built successfully.

![](https://user-images.githubusercontent.com/43500814/163822961-e1e694f9-f726-44c9-b8e3-2cd28dd06b8b.png)

![](https://user-images.githubusercontent.com/43500814/163825895-d5cbb3e4-f07e-4474-b83e-914305f0f61e.png)

Have run the jar file in console and changes were done successfully
![](https://user-images.githubusercontent.com/43500814/163826282-93cb9c7f-98b4-4139-b236-eef3bdf5cd85.png)






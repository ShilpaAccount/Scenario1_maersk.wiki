There will be test projects which will create and maintained in the solution along the Web and API. The trigger should build all the 3 projects - Web, API and test.The build should not be successful if any test fails.

Answer :

*  This can be done by **integrating the sonarqube tasks** in the build pipeline. Whenever we integrate the testcases in the code, sonarqube uses these testcases to give the code coverage as output. Sonar has 4 different tasks - Prepare analysis using SonarQube, Run CodeAnalysis, Publish QualityGate Result and Break build on Quality Gate Failure.

![image](https://user-images.githubusercontent.com/74064643/103258358-9deb5380-4962-11eb-8472-d864191c5a24.png)

*  The 4th Sonar task is responsible for braking the build if there are any test case failures present.

*  Also the second way is we can use one more approach, by **unchecking the "continue on error"** option present in the control option of testcases task. Which in turn fails the build.

![image](https://user-images.githubusercontent.com/74064643/103258397-c5422080-4962-11eb-9850-2d66db3ba045.png)


image
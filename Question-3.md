The deployment of code and artifacts should be automated to Dev environment.

Answer:

*  The code can be automatically deployed by **enabling the continuous deployment trigger.**

![image](https://user-images.githubusercontent.com/74064643/103258560-7d6fc900-4963-11eb-903a-b37b29a866de.png)


*  We can also select any **specific version or the latest artifact version** which we want to deploy.

![image](https://user-images.githubusercontent.com/74064643/103258583-a09a7880-4963-11eb-8ca4-79a5b2826144.png)

*  We should enable the **_After Release_** option, present in the trigger (**Pre-deployment conditions**) of the Dev Stage environment so that the artifacts are automatically deployed when the build runs fine and artifacts are generated.

![image](https://user-images.githubusercontent.com/74064643/103258597-b314b200-4963-11eb-9ad9-b1c9ef69760c.png)

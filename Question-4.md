Upon successful deployment to the Dev environment, deployment should be easily promoted to QA and Prod through automated process.

Answer:

*  For the automatic flow of code from one environment to other environment, we can add **trigger** to the stages. In the trigger section present in the _pre-deployment conditions_ of QA Stage select the "_**After Stage Trigger**_" and in that we need to give the name of the stage (here DEV) after which we want to trigger the QA stage.

![image](https://user-images.githubusercontent.com/74064643/103258697-3fbf7000-4964-11eb-838d-ada4d7e4bc43.png)

*  And similarly can be done to the QA and PROD stage, in the Prod Stage we can add trigger "_**After Stage**_" and can add stage QA. So the deployment to the PROD stage will be done once the successful deployment is done to the QA stage.
The deployments to QA and Prod should be enabled with Approvals from approvers only.

Answer:

*  For deployments to be enabled by using Approver's Approval in QA stage, we need to add Approver's name to the **Post deployment conditions** by _enabling it in the DEV stage_.

![image](https://user-images.githubusercontent.com/74064643/103258815-be1c1200-4964-11eb-92ba-692e686f3c3e.png)


* Similarly, we need to do the same with QA stage. In the post deployment conditions of the QA stage, we need to add the Approvers name for the PROD stage deployment. So that PROD deployment will be enabled once the assigned approver has approved the request for the deployment.

![image](https://user-images.githubusercontent.com/74064643/103258807-afcdf600-4964-11eb-9830-55165b8d5089.png)


* Whenever we make any changes to our pipeline, we should always save the changes to reflect the saved changes.

![image](https://user-images.githubusercontent.com/74064643/103258794-a17fda00-4964-11eb-9447-40ff4c645e75.png)

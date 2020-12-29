Welcome to the Scenario1_maersk wiki!

The build should trigger as soon as anyone in the dev team checks in code to master branch.
Answer :

This can be done by **enabling the Continuous Integration Trigger** present in the trigger section of the Build Pipeline. We can also check the branch for which we want to create the continuous integration trigger. Here it is the "master" branch.

image

As soon as the dev person commits any changes in the code in the "master" branch, the build gets triggered automatically by generating the artifacts.
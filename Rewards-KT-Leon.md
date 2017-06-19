Scheduled Jobs - Reward WF Job

IE - Rewards - WorkFlow -
Master Reward WF Job - This runs every day morning.

Assigning User to a Package Group - Insert a record into T_UserPackageGroup manually to a package that you require.

CCPID - Used from IBX. When the User registration happens the System inserts record into T_UserPackageGroup with CCPID. And for first a onetime process/flow is 
called to generate the associated rewards with the package he got assigned to.Only PackageGroup at a time can be assigned to a user at a given point of time.

Main Tables = T_UserPackageGroup, T_PackageGroup, T_Package. T_UserReward, T_UserRewardBucket, T_UserRewardExpression, T_UserRewardExpressionGroup,
T_UserRewardExpressionTerm, T_UserRewardExprTermHistory, T_UserRewardLog, T_UserRewardSymbol

Steps -

Pre-requisites - You should have made a manual entry into the T_UserPackageGroup for the user whom you are trying to configure reward.

Create template in Reward Group Templates in Portal.

Create/Select a package and assign the Reward template created above into this Package you created or selected.

Check the T_RewardGroupTemplate table to get the RewardGroupTemplateId and to see if your reward template got added.

Check T_RewardGroup for the Package Id that we added the Reward in the template. You must be able to see the RewardXML and check the activities we added in connection to the reward.

Note - For adding a Dependent relationship - we need to add a new entry into the T_UserPackageGroup with same information as of dependent except change the Relationship code to 3 (for Dependent) or 
whichever is ideal for your scenario.

Note - Once a Reward is created in Reward Group template and then added to the Package Group. Changes to Reward Group template wont carry over to the Package where we 
added the Reward. Because when adding a Reward template to the Package, a copy of the template is created and assigned to the package. so any change you want to make after
adding Reward to the Package you need to make it inside the package inside the reward.

When the job for Rewards run data would go into the following tables -

We would have records in T_UserReward
We would have records from the Buckets in the _UserRewarBucket.
We would have records in T_RewardExpression forom the datas in portal tabs ToEarn, ToRedeem, BlockedBy.
Conditions or expression we add using AND in the ToEarn tab goes into the T_UserRewardExpressionGroup table.
Data related to Activity (ActivityDefinitionID and Focus information).


Connecting a Challenge to a Reward.

1) Add a challenge (Emids Test) into the Package.
2) Save the information with Challenge
3) Add a new Reward with Earn Expression as Challenge Complete.
4) To visually see the challenge in a mobile app then use the tags in the right corner of the modal to link "Challenge".

New User Added to that Packagegroup. Not new user in context of the entire system.
Master Template WF Reward Process.
Run the flow - Process Rewards for single user.
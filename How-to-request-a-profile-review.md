# Step 0: Introduction to dataset profile reviews

## Workflow for dataset profile reviews
<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/profile-review-process.svg"><br>
Figure 1: Dataset profile review process</p>

## State changes for dataset profile
<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/state-diagram-profile-vocab-review.svg"><br>
Figure 2: Dataset profile state changes</p>

# Step 1. Request peer review 

![Github branch dev flow](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-branch-dev-flow.png)

1. Ensure that you are working on the **_dev_** branch in Github.  
2. When the profile is ready for peer review, change the **Profile Status** text at the bottom of the **README.md** to "Peer reviewed".  

<p align="center">
<img src="https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/profile-status.png">

3. Click the **New pull request** button. Note: the **Compare & pull request** button does the same thing.  

![Github pull request](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-pull-request.png)

4. On the **Open a pull request** screen, do the following:  
  a. Check that the comparison is between **base:master** and **compare:dev-xxx**  
  b. Enter "Please peer review" or other meaningful title in the title field. e.g. If this is a second peer review, enter "Peer review version 2".  
  c. Click the **Reviewers** cog and select at least two peer reviewers.  
  d. Click the green **Create pull request** button.  

![Github pull request details](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-pull-request-details.png)

5. The peer reviewers will receive a request to review the profile. See [How to review a Dataset Profile](https://github.com/geological-survey-of-queensland/gsq-info-model/wiki/How-to-review-a-Dataset-Profile)  
6. Make changes to the **_dev_** branch if peer reviewers request such.  
7. When the peer reviewers have completed their review, they can approve the request.  
8. The **_dev_** branch is now merged into the **_master_** with the status of "Peer reviewed".
9. You can now delete the **_dev_** branch (if not already done by the peer reviewer).

# Step 2. Request technical review

![Github branch tech review flow](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-branch-tech-flow.png)

1. Ensure that you are working on the **_master_** branch in Github.  
2. Create a new branch off the master called "for-tech-review". 

![for-tech-review branch](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-tech-review-branch.png)
 
3. Switch to the **_for-tech-review_** branch if you haven't already.  
4. When the profile is ready for tech review, change the **Profile Status** at the bottom of the README.md to "Tech reviewed".  
5. Click the **New pull request** button. Note: the **Compare & pull request** button does the same thing.  

![Github pull request](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-pull-request-tech.png)

6. On the **Open a pull request** screen, do the following:  
  a. Check that the comparison is between **base:master** and **compare:for-tech-review**  
  b. Enter "Please tech review" or other meaningful title in the title field. e.g. If this is a second tech review, enter "Tech review version 2".  
  c. Click the **Reviewers** cog and select the group **geological-survey-of-queensland/data-managers Data Managers**.  
  d. Click the green **Create pull request button**.  

![Github pull request details](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-pull-request-details-tech.png)

7. The tech reviewers will receive a request to review the profile. See [How to review a Dataset Profile](https://github.com/geological-survey-of-queensland/gsq-info-model/wiki/How-to-review-a-Dataset-Profile)  
8. Make changes to the **_for-tech-review_** branch if peer reviewers request such.  
9. When the tech reviewers have completed their review, they can approve the request.  
10. The **_for-tech-review_** branch is now merged into the **_master_** with the status of "Tech reviewed".
11. You can now delete the **_for-tech-review_** branch (if not already done by the tech reviewer).

# Step 3. Request Data Custodian review

![Github branch tech review flow](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-branch-custodian-flow.png)

1. Ensure that you are working on the **_master_** branch in Github.  
2. Create a new branch off the master called "for-custodian-review". 

![for-tech-review branch](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-custodian-review-branch.png)
 
3. Switch to the **_for-custodian-review_** branch if you haven't already.  
4. When the profile is ready for custodian review, change the **Profile Status** at the bottom of the README.md to "Custodian approved".  
5. Click the **New pull request** button. Note: the **Compare & pull request** button does the same thing.  

![Github pull request](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-pull-request-custodian.png)

6. On the **Open a pull request** screen, do the following:  
  a. Check that the comparison is between **base:master** and **compare:for-custodian-review**  
  b. Enter "Please perform custodian review" or other meaningful title in the title field.
  c. Click the **Reviewers** cog and select the Data Custodian.  
  d. Click the green **Create pull request button**.  

![Github pull request details](https://github.com/geological-survey-of-queensland/gsq-info-model/blob/master/wiki-photos/github-pull-request-details-custodian.png)

7. The Data Custodian will receive a request to review the profile. See [How to review a Dataset Profile](https://github.com/geological-survey-of-queensland/gsq-info-model/wiki/How-to-review-a-Dataset-Profile)  
8. Make changes to the **_for-custodian-review_** branch if the custodian requests such.  
9. When the Data Custodian has completed their review, they can approve the pull request.  
10. The **_for-custodian-review_** branch is now merged into the **_master_** with the status of "Custodian approved".
11. You can now delete the **_for-custodian-review_** branch (if not already done by the reviewer).
12. You've done it! :grin:


## For working on the project and adding a new feature:

### Be on staging or your front/back-end_team_# branch and when you want to add a new feature follow the following steps
- git checkout -b "featurename"
- Do your work now and alter your code and whatnot
- git add .
- git commit -m "enter a message about what you did"
- git switch front/back_end_team_#
- git merge "featurename" (note: featurename can be whatever you want it to)

## For getting new files that were uploaded to main/staging
- Be on the main branch on your gitBash
- git fetch + git pull
- git switch staging
- git merge main

## How to Delete merged branches

Use this code:
- git branch --merged| egrep -v "(^\*|master|main|staging|skip_branch_name)"
  - Where "skip_branch_name" is the name of branches you'd like to skip. Main and Staging are already included

For your local machine to do a delete sub:
- git branch --merged | egrep -v "(^\*|master|main|dev)" | xargs git branch -d
  - above command will delete any branches that are merged into the current branch you are in.
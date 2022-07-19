# Project 3 Sprint Meeting 7/19 First Meeting

## Goals: Set-up Sprint (ENDS Thursday 7/21)
- Git-Repository set-up for ALL project member
  - Everyone understands the proper work-flow
- Relay communication from (Discussed Information)
  - Group understands task
- Familiarize ourselves with the code-base
  - Everyone is able to run the application.
  - Once set up, all local machines are able to run application

## Discussed Information:
- Git Repository setup SAVE FOR LAST AFTER LUNCH
  - Leads need to make the repository where we’ll work
    - Main
    - Final2
    - Final2Last
    - Staging
  - Everyone:
    - Clone 
    - Checkout -b “branch name”
    - Explain the workflow:
      - Workflow:
      - When you are going to work, before you start: always make sure you’re checked out of staging with -b to a branch of your own 
        - Checkout -b “name” makes it such that it copies all of the files in the current branch and makes a new branch from the repository you checked out from.
    - After they make their changes and everything they’ve done is DONE
    - Do a git add . 
    - git commit -m “message”
    - Git switch staging
    - Then do: Git merge “branch name you checked out earlier”
    - Followed by a git fetch, then git pull
    - IT IS IMPERATIVE THAT BEFORE PUSHING TO STAGING, REGRESSION TESTING MUST BE DONE AND MUST PASS
    - Git push

 - Kanban board
    - Leader manages a Kanban board for their group
    - Make a separate project in the Git repository to keep track of your own kanban board.
 - Testing Documentation
    - Leaders will make an aggregate testing documentation
    - Run through the columns and how we want that document set up.
 - Who is doing what:
    - Behavior Driven side (Cucumber / Selenium)
      - Josh
      - Stephen
    - Back-End Side
      - Katie
      - Nathan
    - Back End Notes:
      - Springboot vs JUnit email sent to center of excellence

## Velocity Discussion:
 - Velocity: how we determine how what % of the project is being completed and progressed per unit time.
 - SMART Goals 
    - Create Goals with
       - A concrete objective that is measurable
       - Tell ourselves(by extension our leaders) an honest amount of time it will take to do the task
         - And any extra things that need to be done:
            - Looking things up
            - Given the task, look through and blueprint it inside your mind and establish whether you can do it from scratch or whether there is something you won’t be able to do.
            - Completing the Aggregate testing documentation for a test will do this.
 - MAKE PAGES WITHIN THE AGG. TESTING DOCUMENT TO SEPARATE / ORGANIZE

## TimeLine Prediction (By Nathan)
### Due Date: 8/4
### 3 Weeks
#### Week 1: 7/19 - 7/22
 - Set-up and familiarization
 - Organizational Structure
 - 7/22 Friday
    - Populating Testing Documentation
    - Populating Kanban boards
#### Week 2: 7/25 - 7/29
  - Writing tests
  - Bulk work
  - 1-2 Sprints this week
#### Week 3: Finalization
  - Build presentation
  - Testing screenshots
  - Final bug-fixes
### 8/2 Cut-off date for coding
#### No code may be pushed up at this point any further
 - Only Nathan can manage pull requests on github repo at this point.

## Important Note!
If FrontEnd/BackEnd finishes early, Nathan’s integration programme plan
Have 10 or 8 people with nothing to do.
First thing that has to happen:
1 Part of group: Start/Prepare week 3 materials ahead of time
4-5 people: with 1 leader
Other half of the group:
Integrate to the other team to support
Debugging


## Demo on Git stuff:
1. Show everyone how to clone the 220531-JWA-Project-3 to a specific location
2. Show everyone how they’re supposed to work
  - Make sure everyone is on staging (git switch staging)
  - Do a git pull
  - Demonstrate the (git checkout -b featurename) function
  - Do the git add . then git commit -m “demonstration”
  - Then show them how to merge (git switch back to staging THEN git merge)
  - How we’re going to be working on the project
    - Branch setup:
      - Main
      - Staging
      - Team_name1
          - Each person’s custom branch name
      - Team_name2

## Current Issues:
- Springboot needs a connection.properties or something equivalent
- We don’t have their DBeaver nor their AWS RDS information
So we’ll need to create/populate that


# 7.3. Create New Release

Lets assume we are in DEVELOPMENT_V0.8 going to DEVELOPMENT_V0.9. This means that we need to follow the procedures below for the repositories listed in [7.1](List-of-HASCO-Repo-GitHub-Repositories)



## Step 1

Coordinator discusses new release with team.

## Step 2

Coordinator notifies DevOps of new release.

## Step 3 (DevOps in DEVELOPMENT_V0.8)

Change "minimum-stability": "dev" to "minimum-stability": "stable" in /composer.json file.

## Step 4 (DevOps in DEVELOPMENT_V0.8)

Commit all changes and create a Pull Request.

## Step 5 (Coordinator)

Merge all DEVELOPMENT_V0.8 into Main

## Step 6 (Coordinator)

Create new branch DEVELOPMENT_V0.9 from Main

## Step 7 (DevOps in DEVELOPMENT_V0.9)

Change "minimum-stability": "stable" to "minimum-stability": "dev" in /composer.json file.

## Step 8 (DevOps in DEVELOPMENT_V0.9)

Commit all changes and create a Pull Request.

## Step 9 (Coordinator in DEVELOPMENT_V0.8)

Rename DEVELOPMENT_V0.8 to RELEASE_V0.8

[Back](Git-and-GitHub)
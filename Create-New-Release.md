# 7.3. Create New Release

Lets assume we are in DEVELOPMENT_V0.8 going to DEVELOPMENT_V0.9

Step 1: Change "minimum-stability": "dev" to "minimum-stability": "stable" in /composer.json file.

Step 2: Commit all changes and create a Pull Request.

Step 2: Merge all DEVELOPMENT_V0.8 into Main

Step 3: Create new branch DEVELOPMENT_V0.9 from Main

Step 4: Change "minimum-stability": "stable" to "minimum-stability": "dev" in /composer.json file.


Step 5: Rename DEVELOPMENT_V0.8 to RELEASE_V0.8

[Back](Git-and-GitHub)
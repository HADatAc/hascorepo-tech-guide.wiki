# 7.3. Create New Release

Lets assume we are in DEVELOPMENT_V0.8 going to DEVELOPMENT_V0.9

Step 1 (In DEVELOPMENT_V0.8): Change "minimum-stability": "dev" to "minimum-stability": "stable" in /composer.json file.

Step 2 (DEVELOPMENT_V0.8): Commit all changes and create a Pull Request.

Step 3: Merge all DEVELOPMENT_V0.8 into Main

Step 4: Create new branch DEVELOPMENT_V0.9 from Main

Step 5 (DEVELOPMENT_V0.9): Change "minimum-stability": "stable" to "minimum-stability": "dev" in /composer.json file.

Step 6 (DEVELOPMENT_V0.9): Commit all changes and create a Pull Request.

Step 7 (DEVELOPMENT_V0.8): Rename DEVELOPMENT_V0.8 to RELEASE_V0.8

[Back](Git-and-GitHub)
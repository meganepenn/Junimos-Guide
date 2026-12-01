Project Title: The Junimo's Guide

Databases: 
    1. https://www.kaggle.com/datasets/jessicaebrownstardew-valley-full-catelog
        - all fish information
    2. https://www.kaggle.com/datasets/juletopi/stardew-valley-crops-updated
        - all crop information
    3. https://www.kaggle.com/datasets/srgiomanhes/stardew-valley-villagers-dataset
        - character information
    4. https://stardewvalleywiki.com/Stardew_Valley_Wiki
        - wiki used for additional gameplay information and community center requirements

Description/Goal: A tracker for the video game Stardew Valley orginally created by ConcernedApe. The goal of this tracker is for users to save their game progress and easily reference which items they've yet to collect. This minimal design lists the villagers and items in game, along with relevant gameplay information. Additionally, it allows the user to check boxes for each item. 

Interaction: Upon login, a user is able to view analytics about the game, add to their community center progress, and keep track of their different farms/accounts.

**TO RUN**
python 3 [inital file path]/junimos-guide/tracker/app.py
- A link to server will appear. CMD + Click to open.

The application needs a MySQL database. It defaults to a local `stardew` database
with user `root` and an empty password. Set `MYSQL_HOST`, `MYSQL_PORT`,
`MYSQL_USER`, `MYSQL_PASSWORD`, and `MYSQL_DATABASE` in the environment to use
other connection details. On Vercel, configure these variables for production and
redeploy; the database must be reachable from Vercel. Never commit credentials.

The checked-in `tracker/database/schema.sql` is an older, incomplete schema and
does not match the current application queries. Use the schema and data from a
working installation when provisioning the hosted database; this file alone will
not initialize the application successfully.

Recording: 
    - at this YouTube link (too large for github): https://youtu.be/KxDGo6bjI9s

ER Diagram: In the files under "ER_Diagram.png"

Analytical Views: 
    1. Completion Status
        - shows each room in the community center and how far the player has made it in those rooms
    2. Rooms
        - shows an overview of each room and which ones could be hardest
    3. Birthdays
        - displays a calendar of villager birthdays and a summary of their distribution

GitHub Repository: https://github.com/meganepenn/Junimos-Guide.git

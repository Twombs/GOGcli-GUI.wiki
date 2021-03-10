### INTERACTING WITH GOG

You should now see the main program window like the following image.

![](https://github.com/Twombs/GOGcli-GUI/blob/main/Tutorial/Tutor_04.png?raw=true)

With your '**Cookie.txt**' file populated with required data, we are nearly good to go.

Before we continue, you may want to change some settings on the **SETUP** window - **Language** and **OS**.

You may also want to set a different '**Download Destination**' on the main program window, and the type of naming for game sub-folder titling.

> While you can browse and set the main download destination path, you can also if you wish, set an alphanumeric sub-folder based on the first character of a game title, made uppercase (this happens on-the-fly during downloading). There are two conventions for the game title folder, which is also created during downloading. The first and the program default, is the '**Slug**'. This is a lowercase name that only features alphanumeric characters and underslashes, much as the old _GOG Downloader_ created (not sure about _Galaxy_). The second, is the normal game '**Title**', with any lower and uppercase and other characters, though illegal filename characters are stripped or replaced.

> An example of a '**Slug**' is '**freespace_expansion**', while its normal '**Title**' is '**Descent: Freespace Battle Pack**' (which is **Descent - Freespace Battle Pack** as a legal folder name).

10. Click on the **CHECK or GET GAMES LIST** button.

> This will give an error if no web connection or the '**Cookie.txt**' file is missing a line starting with '**gog-al=**'.

> _NOTE - Depending on how many games you have in your GOG library, this process could take a little while, though it is likely to be less than 10 minutes, dependent on your web connection. You will see at least one black console window popup._

> The process does a few things. First it downloads information from each of your GOG library game pages (100 games per page). It is pretty basic limited data. The first page also lists how many pages overall, and that is used to determine how many to download. The GUI collates them all into one big file called '**Games.txt**'. Once complete, the GUI then parses that file to extract Slug, Title, game ID and some other values, which you can see in a resulting '**Games.ini**' file. It also uses the **Title** and game **ID** to create a file called '**Titles.txt**', which it uses to quickly populate the '**Games**' list on the GUI, and on every subsequent program start.

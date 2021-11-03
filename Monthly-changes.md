1. Grab the [announcement template](https://github.com/Gehock/zeusops-server-info/wiki/Monthly-announcement-template.md) to Notepad++ or similar
2. Figure out current terrains and create a diff of new terrains. For example:
   1. Find previous announcement
   2. Copy terrains from the announcement, remove lines starting with '-', rename lines starting with '+' to ' ' (space)

      For example:

      ```diff
      + Isla Duala
      + Khoramshahr
        Kujari
        Lingor & Dingor
      - Lythium
      - Mull of Kintyre
      - G.O.S. N'ziwasogo v2
      + Rosche
      + Scottish Highlands
      ```

      ->

      ```diff
        Isla Duala
        Khoramshahr
        Kujari
        Lingor & Dingor
        Rosche
        Scottish Highlands
      ```

   3. Check the results of the community poll. Add any new terrains to the list and mark with '+'.
   4. Check the results of the Zeus terrain poll. Mark added terrains with '+' and removed (no votes) terrains with '-'. Keep existing terrains as ' '. Also check #events (and maybe #zeuses) to see if there are any upcoming missions that use modded terrains.

      For example

      ```diff
      + Fallujah
      - Isla Duala
      - Khoramshahr
        Kujari
      - Lingor & Dingor
      + G.O.S. N'ziwasogo v2
        Rosche
        Scottish Highlands
      + Tembelan Island
      ```

3. Update the mods on the server

   Note: All mod lists are located under `zeusops@poseidon.zeusops.com:modlists/`

   1. Add any newly added mods to `main.txt` and `allmods.txt`
   2. Delete lines corresponding to removed mods and terrains, add voted in terrains to `main.txt`
   3. Check that the changes on the server match the list created above. `git diff` on WSL is your friend

4. Run `update-mods.sh allmods` (or some batch file with the same effect) to download the new mods and launch the server
5. Update the dependencies of the [zeusopsmod](https://zeusops.com/mod) and the content of the collections: [main](https://zeusops.com/mods), [extra terrains](https://zeusops.com/terrains), [optional pool](https://zeusops.com/optional)
   
   Note: All used mods should be found in the Favourite Mods list of the zeusoperations account. If that is not the case, add missing mods to favourites.

6. Restart the Arma 3 Launcher, check that the dependencies are correct and confirm that you can join the server
7. Update officers
   1. Update TS roles (1x MAJ, 2x CPT, 2x 1LT, rest 2LT). People not voted in and those left out of the polls go to 2LT
   2. Update the [Attendance](https://zeusops.com/attendance) sheet
   3. Update the members of the [zeusops-co](https://groups.google.com/g/zeusops-co/members) Google Group (grants edit access to the Attendance sheet and others)
8. Post screenshots of the mod and CO votes to #community, copy image URLs to the announcement
9. Fill in the announcement template
   1. Write explanations for any unusual mod changes (mods that weren't voted, dependencies, workshop reuploads etc)
   2. Remember to check the [meeting notes](https://zeusops.com/co) for any rule changes and other things of note
10. Post the announcement and enjoy the ![:notification:](https://cdn.discordapp.com/emojis/417348567082991621.png?v=1)s
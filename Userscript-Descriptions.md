# Userscript Descriptions

## [Codestone Tracker](https://github.com/Saah7/NeopetsUserscripts/blob/main/codestoneTracker.js)
- Remembers which codestones you have in your SDB
- Tracks your quick stock and Codestones SDB category to update its codestone memory
- Adds links to the training school(s)
  - Adds a link to the Shop Wizard if you don't have a codestone needed to pay for a course
  - Adds a link you can click on to instantly retrieve that codestone from your SDB (needs PIN). Takes 1-2 seconds
  - Adds a link to search your SDB for that codestone if you turn the above links off
- Highlights pets who need codestones you don't own
- Adds a link to the Codestones page of your SDB to the top of the training school page
Note: I can't test it in the Ninja Training School. I'm just guessing it might work?
### Configuration
- PIN autofillers don't work with the PIN input I added. So, if you have a PIN set to the SDB, you have to choose between saving it in `const pin` or setting `iWantToRemoveCodestonesFromMySDBWithAClick` to false.
- `iWantToRemoveCodestonesFromMySDBWithAClick`: `true` adds a link to each codestone you own that allows you to retrieve it from your SDB without leaving the Training School status page. `false` adds another link in its place, to search for that codestone in your SDB in a new tab.
- `pin`: Your PIN, or set it to `''` if you don't have a PIN in the SDB. If you don't want to use your PIN at all, see the configuration above.
- `locale`: The language you play Neopets in. Only makes a difference in the Quick Sort and SDB pages, which is why Chinese (simplified/traditional), Japanese, and Korean aren't options. As far as I can tell, Quick Sort and the SDB are completely broken for these languages. Possible values are `english`,  `nederlands`, `portugues`, `portugues_ok`, `deutsch`, `francais`, `italiano`, `espanol`, and `espanol_ok`. For Portuguese and Spanish, if the letter í is displayed as í, use the `_ok` variant; if it's displayed as �, use the default variant.

## [Grarrl Keno Helper]()
- Autofills the bet of your choice (default 1 NP)
- Adds a button to Grarrl Keno named "Just Play".
  - If you press it, you'll instantly start a round with 10 random eggs. Without it, you'd have to press five different buttons and also type.
  - The button is at the top left corner of the page
- Moves the "Play Again" button to the top left corner of the page
- Styles both buttons to be bigger
- Instantly shows results once the page loads
- Adds text next to the page title saying how many guesses you got right
<img width="808" height="707" alt="image" src="https://github.com/user-attachments/assets/9901d0aa-8eb0-414b-bea0-b1879cf847da" /><img width="810" height="706" alt="image" src="https://github.com/user-attachments/assets/eebc2b1b-38f0-4941-b56c-e27edd8f2ed0" />

## [Godori Pop-Ups Begone](https://github.com/Saah7/NeopetsUserscripts/blob/main/godoriPopupsBegone.js)
- Removes every pop-up from the Godori game
- Allows you to forfeit bypassing the confirmation dialog
- Moves any text from the non-confirmation pop-ups to a collapsible log
- Moves the Godori help text to a collapsible details element
<details><summary>Like this</summary>This is collapsible</details>
<img width="778" height="157" alt="image" src="https://github.com/user-attachments/assets/c14841d3-3ab5-47ca-91db-7dc3525fa5df" />

## [Improve Page Titles](https://github.com/saahphire/NeopetsUserscripts/blob/main/improvePageTitles.js)
- Removes the prefix "Neopets - " from each page title (the tab/window's name)
- Renames a page title in a board to its board's name and the current page
- Renames a page title in a topic to its topic's name and the current page
- Renames the guild board to "<Name of your guild> Chat"
- Renames your Shop Wizard title to "SW - Item Name"
- Adds the pet's name to the title when editing its petpage or petlookup
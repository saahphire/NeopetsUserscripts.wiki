# [Avatars in Reverse Order](https://github.com/saahphire/NeopetsUserscripts/blob/main/avatarsInReverseOrder.js)
Reverses the order in the Neoboards Preferences avatar pop-up so secret avatars are before normal avatars and the most recent avatars are shown first.
<img width="605" height="788" alt="image" src="https://github.com/user-attachments/assets/565255d8-1527-48c9-ba5b-5b362c6fffeb" />

# [Bigger SVG](https://github.com/saahphire/NeopetsUserscripts/blob/main/biggerSVG.js)
Resizes a SVG to 1920px wide, if you're seeing it as its own page (the address in your address bar starts with images.neopets.com and ends with .svg)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bd81436e-71d4-4b0d-882c-71089ae763d6" />

# [Codestone Tracker](https://github.com/Saah7/NeopetsUserscripts/blob/main/codestoneTracker.js)
- Remembers which codestones you have in your SDB
- Tracks your quick stock and Codestones SDB category to update its codestone memory
- Adds links to the training school(s)
  - Adds a link to the Shop Wizard if you don't have a codestone needed to pay for a course
  - Adds a link you can click on to instantly retrieve that codestone from your SDB (needs PIN). Takes 1-2 seconds
  - Adds a link to search your SDB for that codestone if you turn the above links off
- Highlights pets who need codestones you don't own
- Adds a link to the Codestones page of your SDB to the top of the training school page
Note: I can't test it in the Ninja Training School. I'm just guessing it might work?
## Configuration
- PIN autofillers don't work with the PIN input I added. So, if you have a PIN set to the SDB, you have to choose between saving it in `const pin` or setting `iWantToRemoveCodestonesFromMySDBWithAClick` to false.
- `iWantToRemoveCodestonesFromMySDBWithAClick`: `true` adds a link to each codestone you own that allows you to retrieve it from your SDB without leaving the Training School status page. `false` adds another link in its place, to search for that codestone in your SDB in a new tab.
- `pin`: Your PIN, or set it to `''` if you don't have a PIN in the SDB. If you don't want to use your PIN at all, see the configuration above.
- `locale`: The language you play Neopets in. Only makes a difference in the Quick Sort and SDB pages, which is why Chinese (simplified/traditional), Japanese, and Korean aren't options. As far as I can tell, Quick Sort and the SDB are completely broken for these languages. Possible values are `english`,  `nederlands`, `portugues`, `portugues_ok`, `deutsch`, `francais`, `italiano`, `espanol`, and `espanol_ok`. For Portuguese and Spanish, if the letter í is displayed as í, use the `_ok` variant; if it's displayed as �, use the default variant.
<img width="493" height="301" alt="image" src="https://github.com/user-attachments/assets/bf368a2e-d776-4094-b36f-7b0377fced8e" />

# [Daily Quest Links](https://github.com/saahphire/NeopetsUserscripts/blob/main/dailyQuestLinks.js)
Adds links to the description of each daily quest, leading to pages where you can complete each mission. The "Purchase Item" link is a direct link to the purchase of a 5NP Icy Snowball, with no prior confirmation.

# [Gallery Link](https://github.com/saahphire/NeopetsUserscripts/blob/main/galleryLink.js)
Adds a link to your gallery's "edit description" page under the Shop link.
<img width="114" height="161" alt="image" src="https://github.com/user-attachments/assets/06864e82-8d87-4aec-b6a4-0919a5e06764" />
<img width="176" height="340" alt="image" src="https://github.com/user-attachments/assets/5f20d812-b1c8-4621-94d8-887bb7b0fc58" />

# [Grarrl Keno Helper](https://github.com/saahphire/NeopetsUserscripts/blob/main/grarrlKenoHelper.js)
- Autofills the bet of your choice (default 1 NP)
- Adds a button to Grarrl Keno named "Just Play".
  - If you press it, you'll instantly start a round with 10 random eggs. Without it, you'd have to press five different buttons and also type.
  - The button is at the top left corner of the page
- Moves the "Play Again" button to the top left corner of the page
- Styles both buttons to be bigger
- Instantly shows results once the page loads
- Adds text next to the page title saying how many guesses you got right
<img width="808" height="707" alt="image" src="https://github.com/user-attachments/assets/9901d0aa-8eb0-414b-bea0-b1879cf847da" /><img width="810" height="706" alt="image" src="https://github.com/user-attachments/assets/eebc2b1b-38f0-4941-b56c-e27edd8f2ed0" />

# [Godori Pop-Ups Begone](https://github.com/Saah7/NeopetsUserscripts/blob/main/godoriPopupsBegone.js)
- Removes every pop-up from the Godori game
- Allows you to forfeit bypassing the confirmation dialog
- Moves any text from the non-confirmation pop-ups to a collapsible log
- Moves the Godori help text to a collapsible details element
<details><summary>Like this</summary>This is collapsible</details>
<img width="778" height="157" alt="image" src="https://github.com/user-attachments/assets/c14841d3-3ab5-47ca-91db-7dc3525fa5df" />

# [Improve Page Titles](https://github.com/saahphire/NeopetsUserscripts/blob/main/improvePageTitles.js)
- Removes the prefix "Neopets - " from each page title (the tab/window's name)
- Renames a page title in a board to its board's name and the current page
- Renames a page title in a topic to its topic's name and the current page
- Renames the guild board to "<Name of your guild> Chat"
- Renames your Shop Wizard title to "SW - Item Name"
- Adds the pet's name to the title when editing its petpage or petlookup
<img width="1046" height="362" alt="image" src="https://github.com/user-attachments/assets/6dcc6668-accc-4790-a516-b0b24bc83e7a" />

# [Lottery Numbers Generator](https://github.com/saahphire/NeopetsUserscripts/blob/testing/lottery.js)
- Generates numbers for you to play in the lottery
- Ensures these numbers are only repeated the minimum possible amount of times between different tickets
- Buys and generates at the same time
- Adds a button for you to buy your lucky numbers instead of random ones. The button disappears after you buy them.
- Adds both buttons to a fixed location so you don't have to move your mouse between tickets
- Makes both buttons unclickable while the server is processing your request so it doesn't give you an error page
- Actually works.

# [Muted Wheels](https://github.com/saahphire/NeopetsUserscripts/blob/main/mutedWheels.js)
Mutes all wheels (Excitement, Knowledge, etc.) so they don't make that tic-tic-tic sound and don't create an audio element for each tic.

# [Outbox](https://github.com/saahphire/NeopetsUserscripts/blob/main/outbox.js)
Stores and displays your last 100 sent neomails.
<img width="811" height="294" alt="image" src="https://github.com/user-attachments/assets/f717d5ed-fa0a-4365-a284-3ee928105377" />

# [Pet Page Save Changes](https://github.com/saahphire/NeopetsUserscripts/blob/main/petpageSaveChanges.js)
Moves the "Save Changes" button when previewing a pet page so it's always visible in the top left corner of the screen
<img width="498" height="342" alt="image" src="https://github.com/user-attachments/assets/d38736e8-abfa-4c48-bd2d-77aee026e8ef" />

# [Remove Premium Reminders](https://github.com/saahphire/NeopetsUserscripts/blob/main/removePremiumReminders.js)
Removes most of the reminders throughout the website that Premium includes a feature you don't have. This doesn't touch any ads.

# [Remove Tales of Dacardia, Faerie Fragments Spam](https://github.com/saahphire/NeopetsUserscripts/blob/main/removeToDFFSpam.js)
Selects all "Special Reward Unlocked!" neomails, chooses "Delete messages", and focuses the "Go!" button so you only have to press Enter to delete all spammy neomails.

# [Sidebar](https://github.com/saahphire/NeopetsUserscripts/blob/testing/sidebar.js)
Requires two external libraries.
- Adds a sidebar to every page in Neopets that has a header (so, excluding pet pages, error pages, and glitch pages)
- Adds a Settings button to the sidebar, allowing you to customize its appearance and add buttons to it
- Allows you to choose any url or valid CSS image as the background image, as well as your Neopets theme's image
- Allows you to use multiple background images (or their sources), separated by a comma and space (", "). The first image is at the bottom layer, the last image is at the top. The background at the very bottom comes from your Neopets theme. If you want it to be the only background, leave Background Images empty.
- Validates your URL, adding "https://www.neopets.com/" in front of your relative URLs. You shouldn't be using them! They break in the NC mall and premium pages! This attempts to convert them to absolute URLs.
- Allows you to leave the URL blank to make the "button" act as a divider instead. It'll no longer link anywhere, and can have a different color and opacity.
- Allows you to pick an Iconify icon for each button. You can browse their collection of over 200,000 open source icons here: https://icon-sets.iconify.design/ (FontAwesome is obsolete paywalled bloatware)
- Allows you to pick the maximum icon size for icons, but note that since evrything, including icon spacing, is based on that size, increasing it when you have too many icons will make the icons smaller (!)
- Allows you to drag and drop buttons in the Settings window to adjust their order in real time

# [Trading Post Buttons](https://github.com/saahphire/NeopetsUserscripts/blob/main/tradingPostButtons.js)
Adds two buttons next to every username in the Trading Post: one to see more trades by that user, another to neomail them.
<img width="491" height="148" alt="image" src="https://github.com/user-attachments/assets/f96b2b59-4070-447a-8034-6b6111244be4" />

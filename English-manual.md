## Short version
- This short manual teaches you interactively how to use TreeNote. Expand it with 'arrow key right'!
	- Select the next entry with 'arrow key down'
		
		With 'arrow key left' you collapse an entry
		If that is not possible, the parent entry is selected instead
	- Expand all children with 'Shift+arrow key right'
		- Child
			- Child of the child
	- Press 'Tab' (the key left of 'Q') to edit the text of an entry
		'Enter' finishes editing
	- When you press 'Shift+Enter' during editing, you insert a line break
	- Each change is immediately safed. When you close the application you will continue where you left off.
	- Create a new entry with 'Enter'
	- Structuring entries
		- Create a child with 'Shift+Enter'
		- Move the selected entry or the selected entries with 'W' und 'S' vertically
		- Indent the selected entries with 'D'. It will be the child of the entry above it.
		- Indent an entry with 'A'
		- This way entries can be moved in all four directions
	- General
		- Focus the search field with 'Ctrl+F'.
			Type in it. The tree will be filtered.
			Focus the tree again with 'arrow key down'.
			Empty the search field with 'Esc'.
		- Searching for 'blue' finds 'a blue flower' but not 'bluetooth'. Searching for '*blue*' finds 'bluetooth'.
		- Undo changes with 'Ctrl+Z'
		- Select this entry and press 'L' to open the contained URL in your web browser
			https://www.youtube.com/watch?v=dsfROmgVN5U
		- Select this entry and press 'L' to google its text
		- Colors
			- Color an entry with e.g. with 'R'
			- All available colors are listed in the menu 'Edit row -> Color selected rows'
	- Now extend this tree with your own notes and todos!
	- Advanced functions
		- Selecting multiple entries
			- Shift+arrow key down
			- Strg+Click on an entry
			- Shift+Click on an entry to create a coherent selection
			- When moving with e.g. 'W' or coloring with e.g. 'G' the action is always done for the whole selection
		- Copy and paste
			- The text of selected entries is copied to the clipboard with 'Ctrl+C'
			- Wenn du den Baum hier drunter vollständig ausklappst, alle Einträge selektierst, dann mit 'Strg+C' kopierst und in einem Texteditor einfügst...
				- 1
					- 1.1
					- 1.2
						- 1.2.1
			- ...dann wird er so eingefügt, dass die Baumstruktur erhalten bleibt:
				- - 1
						- 1.1
						- 1.2
							- 1.2.1
			- Wenn du eine solche baumartige Stichpunkt-Liste in einem Texteditor kopierst und hier einfügst, werden daraus wieder viele baumartige Einträge
			- Cut with "Ctrl+X"
		- Filters
			- Show and hide the sidebars with the blue button in the top right
			- Click on 'Filters' in the right sidebar to show the available filters
			- Choose e.g. in the 'Color' drop down menu the item 'green'. This inserts some text into the search field which filter the items of the tree.
			- If you are faster with the keyboard you can as well just type 'color=green' oor 'c=g' in the search bar
			- Tags
				- Words which start with a colon are displayed in green and get listed in the right sidebar below 'Tags', e.g. :tag
					Click on a tag inside that list to filter the tree for that tag
				- You can rename tags with a right-click on them
				- You can structure tags hierarchically by concatenating them, e.g. :People:Mum and :People:Jonas
		- Tasks
			- Press 'space' to change the type of an entry from note to task. A checkbox appears in front of the entry. 
			- Press 'space' again to mark the task as done
			- Press 'space' a third time to change the type to note again
		- Opening entries
			- Select this entry. 
				Press "Ctrl + arrow key down" to open the selected entry as the root of the tree view. Then only its children are visible yet.
				- Below the menubar there is a path bar. It shows which entry is currently opened, similar to the path bar of Windows Explorer and Finder of Mac OS X.
				- Open the parent entry of the current opened entry with 'Ctrl + arrow key up'
				- Click on '/' in the path bar to open the root of the whole tree again
				- You can press "Esc" to open the root as well
			- The whole tree is visible in the left sidebar 'quick access'.
				Click on an entry there to open it in the main view
			- The tag sidebar on the right only shows tags of entries which are children of the current opened entry
		- If you are not using time-management / Getting Things Done you can hide the needless columns with "Shift+C". Then the tree is smaller and looks better for long entries.
		- Functions for time-management, e.g. Getting Things Done 
			- Bookmarks
				- Click on the yellow star to save a search
				- Click on a saved bookmark in the sidebar, to fill its text into the search field again
			- Press 'tab' two times to edit the start date of an entry
				- Select a date with the arrow keys
				- Or type e.g. '125' for the date '12.05.'
				- Delete a start date with 'Del'
				- Set a start date per keystroke e.g. '1w' for 'in one week'
			- Reminders
				- The filter "Date until: 1d" shows all entries, whose start date is at most tomorrow. I bookmarked this filter and open it every day.
			- Filter for available tasks
				- Apart from my project list I have an entry called 'Tasks' or 'Next actions'. It's children are a long list of tasks,  some of them have a start date or a tag.
				- To see available tasks only I created a bookmark, which has the two filters 'Hide rows with a future start date' and 'Hide rows with a tag'. Furthermore I don't want to search the whole tree but the entry 'Tasks' only. Therefore I checked 'Save current root item' when I created the bookmark.
			- Recurring tasks 
				- Edit a task so it contains the text repeat=1w and has a start date 
				- If you complete it, its start date is increased by one week 
				- You can also use repeat=1d 1w 1m 1y for day, week month or year 
			- Set the estimated length of an entry with the keys '6' and then '0' to 60 minutes. More key combinations are found in the menu 'Edit entry'.
			- Sort the rows by clicking on the headers 'Estimate' or 'Start date'
			- Projects 
				- Press 'P' to toggle the entry type between note, sequential project, parallel project and paused project
				- Not available tasks in a sequential project are shown in grey and are not found when filtering for tasks, until the tasks above them are not yet done
				- Tasks from paused projects are not found either
				- Tasks from parallel projects are found normally, since they can be done in any order
		- You can move the selected entry below any other entry of the tree with 'F'
		- You can print the currently visible part of the tree with 'Ctrg+P'
		- Internal links
			- If you type # and then any letter during editing an entry, all other entries which start with that letter are listed. Enter insert a suggestion and an internal link is created, e.g. #Internal links# 
			- Open an internal link by pressing 'L'
		- Files
			- Copy a file in your file manager and paste it in TreeNote
			- The key 'L' opens not only web URLs, but also pasted file URLs
			- Open the folder of a file with '.'
		- Backups
			- TreeNote is able to create a backup of the tree e.g. every 30 minutes. If you delete an entry an notice it a first days later, you can open a backup with 'File -> Import'
			- To enable automatic backups open 'File -> Preferences' and choose a backup folder and a backup interval. I recommend choosing a backup folder on a HDD, not on a SSD since SSD drives perish with many write operations.
		- You can change the theme / the background color of TreeNote from dark to bright under 'File -> Preferences'
		- Explore the menu bar for more functions. For example, you can change the font size under 'View'.
	- Time-management / Getting Things Done with TreeNote
		- Use tags for locations and people. 
			- When I work a lot mentally, I feel exhausted... 
			- ...to refresh, I do a :relaxing task like emptying the waste 
		- You may use colors to mark what you want to do today 
		- Archiving 
			- When you complete a project, turn it into a note and move it to completed projects 
		- Define a project by adding two notes below it: 
			- 1. Purpose and principles 
			- 2. Desired outcome 

## Long, auto-translated version
- This quick guide explains interactively how to use TreeNote
- Select the next entry with 'arrow down'
- Open an entry with 'arrow key right'
- Select this entry
With 'left arrow' you fold an entry
If this does not work, the parent entry is selected instead
- More instructions
- Open all children with 'Shift + right arrow'
- Child
- child from the child
- Press 'Tab' (the button to the left of 'Q') to edit the text of an entry
'Enter' completes the editing
- If you press 'Shift + Enter' while editing, the entry will be multi-line
- Every change is saved immediately. When you finish the program and start again, you are where you left off.
- Create a new entry with 'Enter'
- structure entries
- Create a child with 'Shift + Enter'
- Move the selected entry up and down with the keys 'W' and 'S'
- With 'D' you can indent the selected entries, thus make the child of the entry above
- With 'A' you can move out selected entries
- With 'W', 'A', 'S' and 'D' entries can be moved in all four directions
- General
- Focus the search field with 'Ctrl + F'
Type in it. The tree is filtered.
Focus the tree again with 'arrow down'.
Empty the search box with 'Esc'.
- The search for "rain" finds "heavy rain" but not "rainforest". The search for "* Rain *" finds "Rainforest".
- Undo changes with 'Ctrl + Z'
- Select this entry and press 'L' to open the contained URL in the web browser
https://www.youtube.com/watch?v=zNOiNSw5jMY
- Select this entry and press 'L' to google the text
- To dye
- color an entry by typing e.g. Press 'R'
- All available colors can be found at the top of the menu bar under 'Edit entry' -> 'Color selected entries'
- Expand this tree to your own notes and tasks!
- Advanced features
- You can select several entries as follows:
- Shift + down arrow key
- Ctrl + click on another entry
- Shift + click on another entry creates a contiguous selection
If entries are e.g. moving with 'W' or coloring with 'G', you always do this for the entire selection
- Copy and paste
- 'Ctrl + C' copies the text of selected entries
- If you expand the tree completely underneath, select all entries, then copy with 'Ctrl + C' and paste in a text editor ...
- 1
- 1.1
- 1.2
- 1.2.1
- ... then it is inserted so that the tree structure is preserved:
- - 1
- 1.1
- 1.2
- 1.2.1
- If you copy such a tree-like bullet list in a text editor and paste it here, then many tree-like entries
- With "Ctrl + X" you cut out
- Tasks
- Normally every entry is a note. Press the spacebar to set the type of entry to 'Task'. A box appears in front of it.
- Press the spacebar again to unsubscribe
- If you press it a third time, the entry is again a note
- Filter
- Show and hide the sidebars with the blue button on the top right
- Click on the "Filter" heading in the right sidebar to expand it
- Choose e.g. in the "color" dropdown menu "green" off. This inserts a text into the search bar, which filters all entries.
- If you are faster with the keyboard, you can also type in "color = green" or "c = g" directly in the search bar
- Words beginning with a colon are highlighted in green and listed on the right under "Tags". For example: mark
Click on a tag in the tag list to filter
- open entries
- Select this entry.
Press "Ctrl + Down Arrow" to open it and show only its children
- Below the menu bar is a path bar. It shows which entry is currently open as a root, much like the Windows Explorer or the Finder from Mac OS X.
- With "Ctrl + up arrow key" you open the parent entry of the currently open entry
- Click on "/" in the path bar to open the root of the tree again and thus have all entries visible
- You can also press "Esc" to open the root of the tree
- In the left sidebar 'Quick tree' you can see the whole tree.
If you click on an entry there, it will be opened in the main window.
The tag sidebar only displays tags of entries that are children of the entry just opened as root
- Tags
- You can rename tags by right-clicking on them.
- Arrange tags hierarchically by stringing them one behind the other, e.g. : People: Mum and: People: Jonas
- If you do not self-manage, you can hide the unnecessary columns with "Shift + C". This makes the tree wider, which is better with long entries.
- Functions for self-management, e.g. After Getting Things Done
- Press 'Tab' twice to change the start date of an entry
- Use the arrow keys to select the day
- Or type in e.g. '125' for the 12.05.
- With 'Del' you delete the start date
- You can also set the start date by keyboard shortcut, e.g. with "1w" for "in a week"
- Memories
- The filter "Date to: 1d" shows all entries whose start date is at most tomorrow. I have saved this filter as a bookmark and call it daily.
- Filter for Available Tasks
- In addition to the project list, I have a "Tasks" entry. Below him is a long list of tasks, partly with start date and partly with marking.
- In order to get only the available tasks displayed, I have created a bookmark, which has the two filters "Fade lines with a marker off" and "Fade lines with a start date off". In addition, I do not want to filter the whole tree, but directly open the entry "Tasks". That's why I put a tick on "Save current root" when creating the bookmark.
Set the estimated duration of an entry with shortcuts like "6" and then "0" for 60 minutes. Which combinations are there in the "Edit Entry" menu?
- repetitive tasks
- Edit a task so that it contains the text "repeat = 1w" and has a start date
- If you cancel such a task, your start date will be extended by one week instead
- You can e.g. Also repeat = 1d or repeat = 2w or repeat = 3m or repeat = 1y for day, week, month and year
- Sort the results of a filtering by clicking on the column title "Duration" or "Start Date".
- Projects
- Press "P" (see menu "Edit Entry")
- Unavailable tasks in a sequential project are grayed out and are not found to be a task during filtering, because the tasks have to be done first
- Tasks of paused projects are not found in filtering
- Tasks in parallel projects can be done in parallel.
- Bookmarks
- Click on the yellow star during a search / filter to save it as a bookmark
- Click on a saved bookmark to paste its search text into the search bar
- With the key "F" you can move the selected entry under any other entry of the tree
- You can print out the currently visible part of the tree with 'Ctrl + P'
- Internal links
- If you type a # and then a letter when editing an entry, all entries starting with that letter will be suggested. Enter inserts a suggestion to create an internal link, e.g. like this: #Internet links #
- Pressing the "L" key opens the internal link as root.
- files
- Copy a file from File Manager and paste it into Treenote
- With the key "L" you open not only URLs, but also this file
- With the key "E" you open the folder of the file
- Backups
- TreeNote can automatically be used e.g. backup the tree every 30 minutes. If you delete something unnoticed and notice that only days later, you can use "File -> Import" to open a backup.
- To enable automatic backups, you have to select a backup folder under "File -> Settings" and set a backup interval. It is advisable to select the backup folder on an HDD and not on an SSD hard disk because SSD hard disks wear out due to excessive write operations.
- Under "File -> Settings" you can change the style / background color of TreeNote from dark to light.
- Explore the menu bar for more features. Under "View" you can e.g. to increase the font size.
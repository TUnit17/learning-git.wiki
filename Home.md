Welcome to the learning-git wiki!

# Outline
- [iTerm2](#iterm2)
- [IntelliJ](#intellij)
- [PostGres](#postgres)
- [git](#git)
- [vim](#vim)
- [Unix](#unix)
- [tree](#tree)
- [Preview](#preview)
- [Linkz](#linkz)


# iTerm2
* less <test.js> == paginate through with space
* head <test.js> == see the beginning of file
* tail <test.js> == see tail of file
* cmd+d == new terminal on side
* cmd+t == new terminal tab
* ctrl+a == front
* ctrl+e == end
* alt+b == go back
* alt+f == go forward
* ctrl+w == delete word backwards
* highlight + mouse middle click == copy and paste
* right click + annotate == make a note
    * view + annotations == view annotations

# IntelliJ
* cmd+option+v = Extract to variable
* shift+F6 = Rename
* cmd+option+L == format code
* cmd+shift+t == Create test 
* ctrl+shift+r == Run test 
* ctrl+enter == generate a new method
* shift+option+up arrow = Move line up
* cmd+p == show parameter options 
* cmd+y == delete line
* ctrl+g == multi-select
* ctrl+space == autosuggest variable name
* shift+shift == global search
* ctrl+ctrl+gradle+clean+build == run anything + clean and build to check for errors
* cmd+d == show diff

# PostGres
* \psql == go into Postgres mode
* \l == list all databases
* \c <my_db_name> == connect
* \d == list all tables
* \d <my_table_name> == show all columns
* \q == quit


# GIT
* git log --oneline -5 == view commits
* git checkout <my_file> == discard changes 
* git branch -a
* git remote -v
* git amend -m <“my newly amended message”>
* git checkout -b <my_new_branch> == create a new branch and change to it
* git push -u origin <new_branch_name> == push new branch to github
* git push origin main -f == overwrite origin	
* git branch -d <my_local_branch> == delete local branch
* git push origin --delete <my_remote_branch> == delete remote branch
* git show
* git rebase -i HEAD~3 = squash
* git rebase main
	* fix conflicts
        * git add .
     	* git rebase --continue
	* git push -f   (only do -f if needed)
* git reset --soft HEAD~1 == undo the last commit but keep it (do not discard it)
* git remote set-url origin <git://new.url.here>

# VIM
* :q! = quit without saving
* :wq = write quit
* i=insert mode
vim index.js = edit file
* w = move by word forward
* b = back, move by word back
* 0 = move to index 0, beginning of line 
* $ = move to end of line
* gg = beginning of line
* G = end of file
* { = move by spaces up
* } = down
* 6gg = move to a specific line 
* vim +20 <classes.js>
* esc = command mode
	* u = undo
	* ctrl+r = redo
  *	a = move cursor to letter after and start writing 
	* shift+o = move cursor to line above and start writing
	* shift+a = move cursor to end of line and start writing
	* dd = delete/cut entire line
	* dw = delete/cut word
	* db = delete/cut beginning
  * p = paste
  

* move in 4 directions
   k
h    l
   j = jump down


# UNIX
* curl -0 <https://raw.githubusercontent.com/amigoscode/.../classes.js>
* grep  -rni <”#end”> . = search for #end, display row number and search is case-insensitive https://swcarpentry.github.io/shell-novice/07-find/index.html
* man find = manual for find
* find . -name <query-1.sql> == find a file named query-1.sql 
* find . -iname <“main*”> == find all files with name case insensitive
* find . -iname <“*.css”> == find a file with name  .css case insensitive
* find . -name <“MAIN*”> -delete == find and delete (files and folders) that meet condition
* cp <query-1.sql> <query-copy.sql> == make a copy of a file called query-copy.sql
* cp -r <tutorial> <tutorials-copy> == make a copy of a directory, recursively
* cp <*.sql> = copy everything with 
* echo “overwrite something” > query-1.sql == overwrite file // note: > 
* echo “append something” >> query-1.sql == append to file // note: >> 
* cat index.js = view contents of file
* mv <my_file> <my_directory> == move file into folder, assume the current directory has the file and the destination directory
* mv <anotherTestFile.js> <../TestFolder/> == move file up one level
* mv tutorials examples == rename a folder
* touch query.sql == create a file 
* cd ~	== go to root
* rm -r == remove folder and subfolders // Outdated
* trash <my_filename or director> == move file to trash (assumes brew install trash)
* KILL A PORT
   * sudo lsof -i :8080 == find PID on port 8080
   * kill -9 <my_PID> == KILL PORT 

# TREE
* tree <example> = see folder structure

# Preview
* highlight == ctrl+cmd+h	

# Linkz
* https://amigoscode.com/courses/1317178/lectures/30664230
* https://github.com/fefong/markdown_readme/blob/master/README.md#titles
* https://junit.org/junit5/docs/5.0.1/api/org/junit/jupiter/api/Assertions.html

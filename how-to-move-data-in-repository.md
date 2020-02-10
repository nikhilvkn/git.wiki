When we are trying to move a data to a folder in repository, we are notifying git about 2 things,
* We are going to delete the file in present location
* We are creating a file in new location

Consider an example: I want to move file program.py to MiscPrograms folder in my git repository.

`$ ls
 CoreDiskCheck/       DownloadLogs/   MiscPrograms/   README.md            WrapperScriptDocker/ program.py`

`$ mv program.py MiscPrograms/<br>`
`$ git status<br>`
`On branch master<br>`
`Your branch is up to date with 'origin/master'.<br>`
`Changes not staged for commit:<br>`
`(use "git add/rm <file>..." to update what will be committed)<br>`
`(use "git checkout -- <file>..." to discard changes in working directory)<br>`
`deleted:    ../program.py<br>`
`<br>`
`Untracked files:<br>`
`(use "git add <file>..." to include in what will be committed)<br>`
`./`

`$ git rm program.py`

`$ git commit -m "moved pgms to miscprograms"
 $ git push
 $ ls
 CoreDiskCheck/       DownloadLogs/        MiscPrograms/        README.md            WrapperScriptDocker/`

Now after a commit and push to remote, we can see our file is properly moved to a new folder.

NOTE: We can also use `git mv program.py MiscPrograms/`

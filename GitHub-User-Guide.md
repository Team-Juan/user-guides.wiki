### GitHub User Guide

# Change URL of cloned repository

-If you clone someone else's GitHub repository and then try to push it to your own repository you will get an error. You first need to set the remote repository back to your own repository as follows:

-git remote -v

-git remote set-url origin https://github.com/youraccountname/yourrepositoryname.git

Now you should be able to see that the remote has changed:

-git remote -v

And push your local repository up to github:

-git push -u origin master

After the above steps you only need to type the following after changing any files in the repository:

-git add .

-git commit -am "message about changes made"

-git push

# Headers
# H1(#H1)
## H2(##H2)
### H3(###H3)
#### H4(####H4)
##### H5(#####H5)
###### H6(######H6)
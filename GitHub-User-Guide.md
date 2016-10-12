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

# Links

[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with title](https://www.google.com "Google's Homepage")

[I'm a reference-style link][Arbitrary case-insensitive reference text]

[I'm a relative reference to a repository file](../blob/master/LICENSE)

[You can use numbers for reference-style link definitions][1]

Or leave it empty and use the [link text itself].

URLs and URLs in angle brackets will automatically get turned into links. 
http://www.example.com or <http://www.example.com> and sometimes 
example.com (but not on Github, for example).

Some text to show that the reference links can follow later.

[arbitrary case-insensitive reference text]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com
I'm an inline-style link

I'm an inline-style link with title

I'm a reference-style link

I'm a relative reference to a repository file

You can use numbers for reference-style link definitions

Or leave it empty and use the link text itself.

URLs and URLs in angle brackets will automatically get turned into links. http://www.example.com or http://www.example.com and sometimes example.com (but not on Github, for example).

Some text to show that the reference links can follow later.
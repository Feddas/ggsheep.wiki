Welcome to the ggsheep wiki! We're developing some of this game privately.

# Concurrent Private & Public repo

### Setting up to connect to the private repo using TortiseGit

1. right click TortiseGit->Settings
2. Use the tree on the left to click Git->Remote
3. Rename "origin" to "originGithub"
4. Click "Rename" then click OK to exit the dialog, this clears the fields.
5. repeat steps 1-2. Then create a new Remote called "originBitbucket"
6. enter the URL for the remote.
7. click "Add New/Save".
8. Say no to flags and yes to fetch now.

After fetching you should have a new "sanitized" branch. This branch is where the public code lives.

### Adding new open source features

Features in the "master" branch should not be merged into the "sanitized" branch. If you want to push your code publically, work in the "sanitized" branch.

1. Use typical branch switching to change to the "sanitized" public version of the code base.
2. Push to GitHub.
3. Merge "sanitized" into "master".
4. Push to BitBucket.

### Committing to public using TortiseGit 

1. Make sure you're on the "sanitized" branch. right click TortiseGit->"Switch/Checkout"
2. When you push make sure:
    1. Ref->Local: is "sanitized"
    2. Ref->Local: is "master"
    3. Destination->Remote: is "originGithub"
3. click "ok"

Reference material
1. Create two branches master and sanitized.
2. Create two remotes private and public.
3. "git push private master" will push the master branch to private repo
4. "git push public sanitized:master" will push the sanitized branch to public.
This can be enhanced by setting up the default upstreams for the branches and with some merge-foo.
However I'm not sure going this route is a great idea - it'd be pretty easy to make a mistake and accidentally publish your secrets. Perhaps you can create a git hook to detect this?
 http://www.reddit.com/r/git/comments/1x3td5/concurrent_private_and_public_repo_versions/

How "with branches" works
http://stackoverflow.com/questions/15056327/how-do-i-synchronise-two-remote-git-repositories
Welcome to the ggsheep wiki! We're developing some of this game privately.

# concurrent_private_and_public_repo_versions

With branches
1. Create two branches master and sanitized.
2. Create two remotes private and public.
3. "git push private master" will push the master branch to private repo
4. "git push public sanitized:master" will push the sanitized branch to public.
This can be enhanced by setting up the default upstreams for the branches and with some merge-foo.
However I'm not sure going this route is a great idea - it'd be pretty easy to make a mistake and accidentally publish your secrets. Perhaps you can create a git hook to detect this?
 http://www.reddit.com/r/git/comments/1x3td5/concurrent_private_and_public_repo_versions/

How "with branches" works
http://stackoverflow.com/questions/15056327/how-do-i-synchronise-two-remote-git-repositories
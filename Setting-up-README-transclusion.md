As explained in [Including READMEs from other repositories](http://loopback.io/doc/en/contrib/Including-READMEs.html), the doc site can "transclude" or reuse READMEs from other repos.

Here is a closed PR that was never landed that shows an example for LoopBack 4: 
https://github.com/strongloop/loopback.io/pull/499/files

To set this up for a new LoopBack release, do the following:
- Add a new shell script, for example `update-readmes-lb4.sh` that lists all the READMEs to be used.  It doesn't have to be a complete list: You can add more later.
  - Make sure to set the destination appropriately, e.g. for LB4 `DEST="pages/en/lb4/readmes/$repo.md"`
- 
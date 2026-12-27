# Copyright source purge

Removed the copyrighted source material from the working tree, including src/, the generated site/source copy, and site/evidence/chapter-text. Updated the README and site README to state exactly: “The SRC is not included because of copyright assholes.” Rewrote all reachable Git history to remove those paths, deleted filter backups, expired reflogs, pruned unreachable objects, and force-updated origin/dev with an explicit lease.

Verification found no source paths in the current tree or any reachable commit. The source directory is absent, the working tree is clean before this note, and the rewritten branch is c3828b8.

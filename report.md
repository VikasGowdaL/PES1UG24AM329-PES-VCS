# PES-VCS Lab Report
Name: Vikas Gowda
SRN: PES1UG24AM329

## Screenshots
(Add your screenshots here after submitting)

## Q5.1
How would you implement pes checkout <branch>?
To implement checkout, three things need to happen. First, update .pes/HEAD to contain
ref: refs/heads/<branch>. Second, read the target branch's commit, get its tree hash, and
recursively restore all files from the tree objects back into the working directory. Third,
update the index to match the checked-out tree. This is complex because you must handle
files that exist in the current branch but not the target (they must be deleted), files that exist
in the target but not current (they must be created), and files that differ between branches
(they must be overwritten).

## Q5.2
How would you detect a dirty working directory conflict during checkout?
For each file in the current index, recompute its SHA-256 hash and compare it to the stored
hash. If they differ, the file has been modified but not staged. Then compare the current
index entries against the target branch's tree entries. If any file that differs between
branches also has uncommitted working directory changes, checkout must refuse. This
requires no extra metadata — just the index hashes and the object store.

## Q5.3
What happens when you commit in detached HEAD state?
When HEAD contains a raw commit hash instead of a branch reference, new commits are
created and HEAD is updated to point to the new commit hash directly. However, no branch
pointer is updated, so these commits have no branch tracking them. If the user switches to
another branch, these commits become unreachable and will eventually be deleted by
garbage collection. To recover them, the user can create a new branch pointing to the
detached HEAD commit using git branch <new-branch> <hash> before switching away.

## Q6.1
Algorithm to find and delete unreachable objects:
Start from all branch refs in .pes/refs/heads/. For each branch, read its commit hash and
do a depth-first traversal: mark the commit as reachable, then mark its tree, then recursively
mark all blobs and subtrees in that tree, then follow the parent pointer and repeat. Use a
hash set to track all reachable object IDs. After traversal, list all files under .pes/objects/
and delete any whose hash is not in the reachable set. For a repository with 100,000 commits
and 50 branches, assuming an average of 10 tree/blob objects per commit, you would visit
roughly 1,000,000 objects during the reachability traversal.

## Q6.2
Race condition between GC and concurrent commit:
The race works like this: GC scans all refs and builds the reachable set, then a concurrent
commit starts and writes a new blob object, then GC deletes all unreachable objects (the
new blob hasn't been referenced by a commit yet so it looks unreachable), then the commit
tries to create a tree referencing the now-deleted blob — resulting in a corrupt repository. Git
avoids this by using a "grace period" — objects newer than a certain time threshold
(typically 2 weeks) are never deleted by GC, giving in-progress operations time to complete
and reference them before GC can touch them.

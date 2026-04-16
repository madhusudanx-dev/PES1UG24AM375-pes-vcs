# PES-VCS Lab Report

## Student Details

- Name: Madhusudan P.
- SRN: PES1UG24AM375
- Repository Name: `PES1UG24AM375-pes-vcs`

## Screenshot Evidence

### Phase 1

**1A. `./test_objects` output**

![Phase 1A](screenshots/1A_test_objects.png)

**1B. Sharded object store**

![Phase 1B](screenshots/1B_object_store.png)

### Phase 2

**2A. `./test_tree` output**

![Phase 2A](screenshots/2A_test_tree.png)

**2B. Raw tree object (`xxd`)**

![Phase 2B](screenshots/2B_tree_xxd.png)

### Phase 3

**3A. `pes init` -> `pes add` -> `pes status`**

![Phase 3A](screenshots/3A_init_add_status.png)

**3B. Text-format `.pes/index`**

![Phase 3B](screenshots/3B_index_contents.png)

### Phase 4

**4A. `pes log` with three commits**

![Phase 4A](screenshots/4A_pes_log.png)

**4B. `find .pes -type f | sort`**

![Phase 4B](screenshots/4B_pes_files.png)

**4C. `HEAD` and branch reference**

![Phase 4C](screenshots/4C_refs.png)

### Final Integration Test

![Final Integration](screenshots/final_integration.png)

## Analysis Answers

### Q5.1 Branch checkout

To implement `pes checkout <branch>`, I would first resolve `.pes/refs/heads/<branch>` to get the target commit hash, then update `.pes/HEAD` so it points to `ref: refs/heads/<branch>`. After that, I would read the target commit object, load its root tree, recursively materialize every tracked file into the working directory, remove tracked files that are not present in the target tree, and rewrite `.pes/index` so it matches the checked-out snapshot. The operation is complex because it is not only a metadata update inside `.pes/`; it must also safely transform the working directory while preserving user data and refusing conflicting overwrites.

### Q5.2 Dirty working directory conflict detection

The index already stores the staged hash plus cached metadata (`mtime`, `size`) for each tracked file. To detect a checkout conflict, I would compare the working directory against the index first: if a tracked file's current metadata differs from the index entry, I would re-hash the current file and compare that hash to the staged blob hash. If they differ, the file has uncommitted local changes. Then I would compare the current branch's tree entry and the target branch's tree entry for the same path. If the working tree is dirty and the target branch wants a different blob for that same path, checkout must stop because switching branches would overwrite the user's local modifications.

### Q5.3 Detached HEAD

In detached HEAD state, `.pes/HEAD` would contain a commit hash directly instead of a branch reference. New commits would still be created normally, but `head_update()` would advance only that direct hash, not any branch file, so the commits become "floating" history with no branch name pointing to them. A user can recover them by creating a branch or reference that points to the detached commit before it becomes unreachable, for example by writing the commit hash into `.pes/refs/heads/<new-branch>` and then updating `HEAD` to that branch.

### Q6.1 Garbage collection

I would implement mark-and-sweep garbage collection. In the mark phase, start from every reachable root reference: each file in `.pes/refs/heads/`, plus `HEAD` if it is detached. Traverse commits, then each commit's tree, then every subtree and blob reachable from those trees. Store visited hashes in a hash set so each object is processed only once. In the sweep phase, scan `.pes/objects/XX/*`; if an object hash is not in the reachable set, delete it. For a repository with 100,000 commits and 50 branches, the traversal would visit each reachable commit once plus the trees and blobs reachable from those commits. The exact total depends on project size and sharing, but it is easily on the order of hundreds of thousands to millions of objects in a long-lived repository.

### Q6.2 GC race with commit

Garbage collection is dangerous during a concurrent commit because a new commit is built in stages: blobs are written first, then trees, then the commit object, and only at the end does a branch ref move to the new commit. A racing GC could scan references before the branch update, decide that the newly written blobs or trees are unreachable, and delete them just before the commit object or branch starts pointing at them. That leaves the repository with broken references to missing objects. Real Git avoids this with coordination and safety windows: it uses locks, temporary object retention, reflogs, and conservative pruning rules so recently created objects are not immediately deleted while another process may still be linking them into reachable history.

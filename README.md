# PES-VCS Lab Report

Name: Raghunandan Kotary  
SRN: PES1UG24AM391  
Repository: `PES1UG24AM391-pes-vcs`

The original lab handout from the template repository has been preserved as `LAB_HANDOUT.md`.

## Build And Test Summary

Platform used for validation: Ubuntu WSL on Windows  
Author configuration used during commit validation:

```bash
export PES_AUTHOR="Raghunandan Kotary <PES1UG24AM391>"
```

Implemented files:

- `object.c`
- `tree.c`
- `index.c`
- `commit.c`

## Screenshots

### Phase 1

#### 1A. `./test_objects`

![Phase 1A](screenshots/1A.png)

#### 1B. `find .pes/objects -type f`

![Phase 1B](screenshots/1B.png)

### Phase 2

#### 2A. `./test_tree`

![Phase 2A](screenshots/2A.png)

#### 2B. Raw tree object with `xxd`

![Phase 2B](screenshots/2B.png)

### Phase 3

#### 3A. `pes init` → `pes add` → `pes status`

![Phase 3A](screenshots/3A.png)

#### 3B. `cat .pes/index`

![Phase 3B](screenshots/3B.png)

### Phase 4

#### 4A. `pes log`

![Phase 4A](screenshots/4A.png)

#### 4B. `find .pes -type f | sort`

![Phase 4B](screenshots/4B.png)

#### 4C. `cat .pes/refs/heads/main` and `cat .pes/HEAD`

![Phase 4C](screenshots/4C.png)

### Final Integration

#### Full integration test

![Final Integration](screenshots/final.png)

## Analysis Answers

### Q5.1

To implement `pes checkout <branch>`, I would:

1. Read `.pes/refs/heads/<branch>` to get the target commit hash.
2. Update `.pes/HEAD` so it points to `ref: refs/heads/<branch>`.
3. Read the target commit, then its root tree, and recursively materialize that tree into the working directory.
4. Rewrite the index so it matches the checked-out tree snapshot.
5. Remove tracked files that exist in the current checkout but not in the target tree.

The complex part is the working-directory update. Checkout is not just changing a pointer; it must safely transform the on-disk directory tree while protecting user changes, handling file deletions, nested directories, permission changes, and conflicts between paths.

### Q5.2

To detect a dirty-working-directory conflict using the index and object store:

1. Start from the current index, which represents the last staged view of tracked files.
2. For each tracked path, compare working-directory metadata against the index entry.
3. If metadata differs, re-hash the working file and compare that hash to the blob hash stored in the index.
4. Read the target branch's commit and tree, and map each tracked path to the blob hash that checkout wants to place there.
5. A conflict exists when the working file differs from the index and the target branch wants different content for that same path.

In short, checkout must refuse when the user has local modifications to a tracked file and switching branches would overwrite that path with different content.

### Q5.3

In detached HEAD state, `HEAD` stores a commit hash directly instead of a branch reference. New commits are still created normally, but no branch name moves forward with them. That means the commits can become unreachable once the user checks out another branch.

A user can recover those commits by:

1. Creating a branch at the detached commit before leaving it.
2. Looking up the commit hash later in reflog-like history if such a mechanism exists.
3. Manually creating a branch or ref that points to the orphaned commit hash.

Without a reference, those commits are at risk of eventually being garbage-collected.

### Q6.1

A standard garbage-collection algorithm is mark-and-sweep:

1. Start from every live reference: branch heads, tags if present, and detached `HEAD` if it contains a direct commit hash.
2. Traverse each reachable commit.
3. For every reachable commit, mark its tree.
4. Recursively traverse every reachable tree and mark all child trees and blobs.
5. After traversal, scan `.pes/objects/` and delete any object whose hash is not in the marked set.

The right data structure for reachable hashes is a hash set, because membership checks need to be fast while traversing large object graphs.

For a repository with 100,000 commits and 50 branches, the traversal usually visits close to 100,000 distinct commits, not 5,000,000, because branches often share long histories. The total object visits would be about 100,000 commit objects plus the full reachable tree/blob graph attached to those commits.

### Q6.2

Concurrent GC is dangerous because commit creation is multi-step:

1. Write blobs and trees.
2. Write the commit object.
3. Update the branch reference.

A race appears if GC scans references after the new blobs or trees are written but before the new commit or branch ref becomes visible. GC would see those freshly written objects as unreachable and delete them. The commit operation could then finish and publish a ref to a commit whose tree or blobs are missing.

Real Git avoids this with several protections:

1. It treats recently created objects conservatively.
2. It coordinates object creation and reference updates carefully.
3. It uses lock files and transactional update patterns around refs.
4. Its GC strategy is designed so in-progress object writes are not reclaimed prematurely.

The key idea is that reachability must be evaluated against a stable view of refs and object creation, otherwise GC can collect objects that are only temporarily unreferenced during an in-flight commit.

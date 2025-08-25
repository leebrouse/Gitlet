# GitLet Design Document

- Implements a simplified version of git. Since code compilation may fail with Chinese comments, all code explanations are written in English.
- Many online blogs may not accurately reflect git's design. For a better understanding, refer to the official git documentation.


Compared to git, the main simplifications are:

- ① Only handles flat files in the working directory; does not consider adding folders or files within folders.
- ② Each commit can have at most two parents; only merge commits have two parents.
- ③ Merge conflict handling is greatly simplified: just concatenates the contents of two files. Git itself can resolve conflicts down to the line.
- ④ In case of merge conflicts, a commit is still made, whereas git requires all conflicts to be resolved before committing.
- ⑤ Remote commands are greatly simplified and only consider basic cases.

# Main Utility Classes

## Main

- Receives command-line arguments via Main(String...args). Before calling the specific command method, checks argument count and repository initialization.
- With many branches, to reduce programming errors, reflection is best, but the course staff discourages it. Here, Java 8 method references are used to implement command checking, invocation, and parameter passing, reducing errors.
- Each command is implemented in Repository.java.
- Note: Runnable in Java 8 can be used as a Function (no parameters, returns void). Here, it's used as a function interface, not for multithreading.
- Each command execution is like running main once; all in-memory variables are destroyed after the command ends. Persistent info must be written to disk.

## Repository

**Initialization**
If the repo is already initialized (init() called), .gitlet/HEAD is read into the HEAD variable, which points to the branch name.

**Variables**

- HEAD: Maintains the HEAD pointer, associated with .gitlet/HEAD. On startup, if initialized, reads HEAD from .gitlet, which stores the branch name (e.g., HEAD = master).

**Functionality**

- Implements all command methods. For example, 'add file.txt' calls add().

## Commit

A simple JavaBean recording commit info.

**Fields**

- message (String): Commit message
- commitTime (Date): Commit time (all repos' initial commit time is the epoch, 1970)
- parentId (String): Previous commit's id (id is sha1 of serialized Commit object)
- secondParentId (String): For merges, records the other parent commit id
- fileVersionMap (Map<String, String>): File version list for the commit. Key-value: filename --> version (sha1). If a filename is in fileVersionMap, it is tracked by the commit.

**Methods**

- printCommitInfo(): For the log command, prints commit info.

## FileUtils

File utility class for easier file read/write reuse.

**Methods**

- restoreCommitFiles(Commit commit): Restores all files from a commit to the working directory (overwrites/adds/deletes as needed). Before running, must check for untracked files in the working directory; if any, abort.
- isOverwritingOrDeletingCWDUntracked(String fileName, Commit currentCommit): Checks if a file to be overwritten/deleted is untracked by the current commit.

## BranchUtils

Provides branch-related interfaces:

- Get/set the commit id a branch points to
- List all branches
- Check if a branch exists

**Special Note**

- Branches are stored in .gitlet/branches, filename is branch name, content is commit id (e.g., .gitlet/master)
- For remote branches like origin/master, since Windows filenames can't contain slashes, a folder is created for the remote name (e.g., .gitlet/origin/master). Related interfaces are implemented for branch names like "origin/master".

## IndexUtils

Handles staging area persistence and operations. Maintains two variables: file version list and staged file contents.

**Initialization**

- On each command, if initialized, reads relevant files into indexMap and stagedFileContents.

**Variables**

- indexMap: Staging area's file version list. Static variable, filename --> version (sha1), associated with .gitlet/index. Represents the next commit's fileVersionMap.
- stagedFileContents: Staged file contents. Static variable, version (sha1) --> file content, associated with .gitlet/staged-files. On commit, generates object files and clears stagedFileContents.

**Methods**

- stageFile(String fileName): Hashes a file in the working directory, stores in indexMap and stagedFileContents (not written to disk yet).
- unstageFile(String fileName): Removes a file from indexMap and stagedFileContents (no file operation). If staged twice with different versions, only one is kept; unstage removes the record.
- getStagedFiles(Commit commit): Gets all staged filenames (not in commit or version differs).
- getRemovedFiles(Commit commit): Gets filenames to be deleted in the next commit (tracked by commit but not in indexMap).
- isStaged(String fileName, Commit commit): Checks if a file is staged.
- isRemoval(String fileName, Commit commit): Checks if a file will be removed in the next commit.
- getUntrackedFiles(Commit commit): Gets untracked files in the working directory.
- modifiedNotStagedForCommit(Commit commit): Returns filenames; see code comments for logic.
- deletedNotStagedForCommit(Commit commit): (1) Staged but missing in working dir; (2) Not marked for removal but tracked by commit and missing in working dir.

**Usage**

- Changes to indexMap and stagedFileContents must be persisted via saveIndex().

## CommitUtils

Provides commit-related operations:

- Generate commit objects
- Get commit by id
- Check if a file is tracked by a commit
- Read/write commit to .gitlet/commits (filename is sha1, content is serialized commit)
- Trace ancestors (graph and chain methods)
- Find lowest common ancestor for merges
- Check file consistency between commits (both untracked or both tracked and identical)

**Methods**

- getSplitCommitWithGraph(String branchName1, String branchName2): Finds lowest common ancestor of two branch tips (DFS, intersection, in-degree zero is LCA).

# Local Command Implementation Ideas

## init

- Creates .gitlet folder
- Creates INDEX, HEAD, STAGED_FILE
- Creates folders: commits, objects, branches
- Makes initial empty commit
- Creates master branch file pointing to initial commit

## add

- If file unchanged (same filename->sha1 in indexMap), do nothing
- Otherwise, add to indexMap and stagedFileContents, persist

## commit

- If indexMap and current commit's fileVersionMap are identical, do nothing
- Create new commit, compare with old commit, persist new/changed blobs
- Clear stagedFileContents
- Move branch pointer to new commit

## rm

- If file not tracked by indexMap or commit, error
- If tracked by indexMap, remove from indexMap and persist
- If tracked by commit, delete from working dir and clear stagedFileContents

## checkout (file)

- checkout -- fileName: Restore file from head commit
- checkout [commit id] -- [file name]: Restore file from specific commit
- Does not modify staging area

## checkout (branch)

- Restore all files from branch tip commit to working dir
- Clear staged file contents, copy commit's fileVersionMap to indexMap
- Move HEAD to new branch

## find

- Print all commit ids with matching message

## log

- Print all commits in current branch (chain)

## global-log

- Print all commits in .gitlet/commits

## branch

- Create a new branch file in .gitlet/branches, content is current commit id

## status

- Print status using IndexUtils

## rm-branch

- Delete branch file from .gitlet/branches

## reset

- Restore all files from given commit to working dir
- Move branch pointer to given commit

## merge (project challenge)

- Merges only change current HEAD branch pointer, not the given branch
- See Chinese doc for detailed merge logic and cases
- Handles fast-forward, conflict, and normal merges
- After merge, auto-commit with message "Merged [given branch name] into [current branch name]."
- If conflict, print "Encountered a merge conflict."
- Merge commit has two parents

# Bug Notes

- Switch without break in Main causes errors
- Always check for null pointers
- String is immutable; s = s + "a" creates new object
- getSplitCommit bug: commitTraceBack returns list new->old, must reverse
- merge: branchCommitFiles vs splitPointFiles bug
- After merge, must save commit after setSecondParentId
- After merge, must move branch pointer to new commit
- LCA in DAG: DFS from both tips, intersection, in-degree zero is LCA

# Other Notes

- **Immutable types**: Once created, cannot be changed (String, Integer, etc.)
- **keySet union**: To modify, use new HashMap(map.keySet())
- **Map value update**: map.put(key, map.getOrDefault(key, 0) + 1);

# Project Development Guide (Based on Code Structure & Design)

## Directory Overview

```
proj2/
  ├── gitlet/      # Main source code, all core classes
  └── testing/     # Test-related code
```

---

## 1. gitlet Directory Class Overview

### 1. Main.java

- **Role**: Command-line entry, parses user commands and arguments, checks argument count and repo initialization, calls corresponding Repository methods.
- **Main method**:
  - `main(String... args)`: Program entry, command dispatch.
- **Note**: Each command is implemented in Repository.

---

### 2. Repository.java

- **Role**: Core repo management, implements all Gitlet commands (add, commit, checkout, merge, etc.).
- **Main methods**:
  - `init()`: Initialize repo
  - `add(String fileName)`: Add file to staging area
  - `commit(String message)`: Commit changes
  - `rm(String fileName)`: Remove file
  - `checkout(...)`: Various checkout logic
  - `merge(String branchName)`: Branch merge
  - Other commands: log, status, branch, reset, find, etc.
- **Note**: All state changes go through this class, including file persistence, branch management, commit history, etc.

---

### 3. Commit.java

- **Role**: Commit object, records all metadata for a commit.
- **Fields**:
  - `message`: Commit message
  - `commitTime`: Commit time
  - `parentId`: Parent commit id
  - `secondParentId`: Second parent id for merges
  - `fileVersionMap`: filename to version (sha1) map
- **Main method**:
  - `printCommitInfo()`: Print commit info

---

### 4. CommitUtils.java

- **Role**: Commit utility class, provides methods for generating, finding, tracing, serializing/deserializing commits.
- **Main methods**:
  - `getCommitById(String id)`: Get commit by id
  - `getSplitCommitWithGraph(...)`: Find lowest common ancestor of two branches
  - `isFileConsistent(...)`: Check file consistency between two commits
  - Others: ancestor tracing, tracking checks, etc.

---

### 5. BranchUtils.java

- **Role**: Branch management utility, handles branch creation, deletion, pointer movement, etc.
- **Main methods**:
  - `createBranch(String name, String commitId)`
  - `deleteBranch(String name)`
  - `getBranchCommitId(String name)`
  - `listBranches()`
  - Remote branch related methods

---

### 6. Blobs.java / BlobsUtils.java

- **Role**: File version object and utility. `Blobs` represents a file snapshot, `BlobsUtils` provides storage and retrieval.
- **Main methods**:
  - `saveBlob(String fileName, String content)`
  - `getBlob(String sha1)`

---

### 7. MergeUtils.java

- **Role**: Merge utility, implements merge logic including conflict detection and handling.
- **Main methods**:
  - `merge(...)`: Main merge process
  - `handleConflict(...)`: Handle merge conflicts

---

### 8. Status.java

- **Role**: Implements `status` command, shows repo status (branches, staging area, untracked files, etc.).
- **Main method**:
  - `printStatus()`

---

### 9. Utils.java

- **Role**: General utility class, includes file operations, serialization, sha1 calculation, etc.
- **Main methods**:
  - `readContents(File file)`
  - `writeContents(File file, ...)`
  - `sha1(...)`
  - Other file/dir operations

---

### 10. Dumpable.java / DumpObj.java

- **Role**: Debugging and object persistence interfaces and implementations, aids development and testing.

---

### 11. GitletPath.java

- **Role**: Manages `.gitlet` directory and subdirectory/file paths, for cross-platform compatibility and path joining.

---

### 12. GitletException.java

- **Role**: Custom exception for Gitlet-related errors.

---

## 2. Module Relationship Overview

- `Main` dispatches commands, all commands ultimately call `Repository`.
- `Repository` is the core, calls `CommitUtils`, `BranchUtils`, `BlobsUtils`, `MergeUtils`, etc. for specific operations.
- `Commit`, `Blobs`, etc. are data structure classes, used with utility classes for serialization, deserialization, persistence.
- `Utils` provides low-level file and encryption support.
- `Status`, `Dumpable`, `DumpObj` are auxiliary modules.

---

## 3. testing Directory Overview

- **Purpose**: Stores test code and scripts to verify Gitlet functionality.
- **Structure**:
  - `src/`: Place for test cases (e.g., JUnit tests)
  - `Makefile`: Test automation script for easy build and run
- **Note**: Suggest writing test cases in `src/` to cover all commands, edge cases, and error handling, ensuring both main and error flows are tested.

---

## 4. Development Suggestions

- Implement and self-test core logic in `gitlet` first, then use `testing` for systematic regression testing.
- Use utility class layering to avoid a bloated `Repository`.
- Use exception handling to ensure clear error messages for user command errors.

---

Feel free to request more detailed class/method comments or UML diagrams!

# Project Process & Structure Images

Below are project process, structure, and function-related images from the images directory to help understand module implementation and interaction:

- **infra.png**: Project infrastructure diagram

  ![infra.png](../images/infra.png)

- **process.png**: Main process flowchart

  ![process.png](../images/process.png)

- **add.png**: add command flowchart

  ![add.png](../images/add.png)

- **commit.png**: commit command flowchart

  ![commit.png](../images/commit.png)

- **checkout.png**: checkout command flowchart

  ![checkout.png](../images/checkout.png)

- **merge.png**: merge command flowchart

  ![merge.png](../images/merge.png)

- **logs.png**: log/history flowchart

  ![logs.png](../images/logs.png)

For detailed explanations of each image, refer to the module descriptions and command implementation ideas above.

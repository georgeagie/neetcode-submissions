# NeetCode submissions

My solutions to coding interview problems on [NeetCode.io](https://neetcode.io).
NeetCode GitHub Sync commits my submissions to this repository automatically.

## Languages

The repository has solutions in Python (`.py`), Java (`.java`), and C++ (`.cpp`).

## Layout

NeetCode GitHub Sync makes all paths in this repository. Each path has this shape:

```
<topic>/<problem-id>/submission-N.<ext>
```

- `<topic>` is a NeetCode topic folder. At this time, the only topic folder is `Data Structures & Algorithms/`.
- `<problem-id>` is the NeetCode ID of the problem, for example `two-integer-sum`.
- `submission-N.<ext>` is one submission. The README that NeetCode made for this repository said that `submission-0` is the first submission and `submission-1` is the second.
- In most problem folders, the numbers have gaps, and many folders do not start at `submission-0`.

Example from the repository:

```
.
├── README.md
└── Data Structures & Algorithms/
    ├── binary-search/
    │   ├── submission-1.java
    │   └── ...
    ├── two-integer-sum/
    │   ├── submission-0.java
    │   ├── submission-1.py
    │   └── ...
    └── ...
```

## Browse the code

You need Git.

```sh
git clone https://github.com/georgeagie/neetcode-submissions.git
cd neetcode-submissions
ls "Data Structures & Algorithms"
```

To count the submission files for each language, run this command:

```sh
git ls-files '*/submission-*' | sed 's/.*\.//' | sort | uniq -c
```

## Run a Python solution

Each file holds only the submitted code: usually a `Solution` class, with no tests and no main block.
Many Python files use `List` or `Optional` but do not import them from `typing`.
When you run such a file, some Python versions stop with `NameError: name 'List' is not defined`.

To run a solution, import the names first. Then call the method:

```sh
python3 -c 'from typing import List; exec(open("Data Structures & Algorithms/two-integer-sum/submission-8.py").read()); print(Solution().twoSum([3, 4, 5, 6], 7))'
```

This command prints `[0, 1]`.

Tree and linked-list solutions use the `TreeNode` and `ListNode` classes.
The files define these classes only in comments, so you must write them before you can run these solutions.

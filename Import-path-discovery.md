While building a tree, `pbtree` rewrites every import to a single format that looks like `repository!/dir/file.proto`, e.g.:
```
import "git.enterprise.com/my/project!/api/file.proto";
import "github.com/google/protobuf!/src/google/protobuf/timestamp.proto";
...
```

For the following file tree:
```
└── dir
     ├── file1.proto
     └── file2.proto
```

First, we try to [rewrite](https://github.com/utrack/pbtree/wiki/Rewriting-import-paths) the import if there's any user-supplied rewrites.

Imports in the full format are taken as-is.

Relative and absolute-from-repo-root imports are resolved automatically, so in `file1.proto`:
- `import "file2.proto";` or 
- `import "/dir/file2.proto";`

are rewritten automatically.

Next, we try to rewrite it one more time, so `file2.proto` from the previous example can be rewritten as `curre.nt/project!/dir/file2.proto` as well.

Discovery succeeds if we manage to actually find the file by its full import path.



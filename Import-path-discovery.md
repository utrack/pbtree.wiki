While building a tree, `pbtree` rewrites every import to a single format that looks like `repository!/dir/file.proto`, e.g.:
```
import "git.enterprise.com/my/project!/api/file.proto";
import "github.com/google/protobuf!/src/google/protobuf/timestamp.proto";
...
```

Imagine the following file tree:
```
└── dir
     ├── file1.proto
     └── file2.proto
```


Relative and absolute-from-repo-root imports are resolved automatically, so in `file1.proto`:
- `import "file2.proto";` or 
- `import "/dir/file2.proto";`

are rewritten automatically.
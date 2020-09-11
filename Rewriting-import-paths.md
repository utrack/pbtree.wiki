There's two ways to rewrite import paths without actually touching them:


### per-project mapping
This is a project-scoped rewrite; it will rewrite imports inside your project, but it won't affect any dependencies or projects that import your project.

Use it if **your (existing) project has lots of imports** that pbtree can't resolve, and you don't want to rewrite files themselves.

Run in your shell:

`> pbtree map '<old import>' '<new import>'`

Mapping will be saved to `pbtree.yaml`.

Wildcards are supported; for example, you can map `'dir/*'` to `'cur.repo/proj!/other/dir/*'`.

Every project that imports yours will read `pbtree.yaml` and apply these mappings to protofiles in your repo.

### global rewrite
This is a global rewrite without any scoping. It will affect your imports and your dependencies as well, however it will be ignored by any project that imports yours.

Use it if **your dependencies** have imports that can't be resolved by `pbtree`.

Add a replace to `globalRewrites` section of `.pbtree.yaml`, wildcards are supported:

```
globalRewrites:
    google/api/*: github.com/googleapis/googleapis!/google/api/*
    google/protobuf/*: github.com/google/protobuf!/src/google/protobuf/*
    google/rpc/*: github.com/googleapis/googleapis!/google/rpc/*
    google/type/*: github.com/googleapis/googleapis!/google/type/*
```
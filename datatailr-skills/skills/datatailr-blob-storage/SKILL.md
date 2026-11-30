---
name: datatailr-blob-storage
description: Use Datatailr blob storage to persist and retrieve files and data. Blob storage is a key-value store for arbitrary binary data accessible from any job. Use when the user asks to store data, save files, share data between jobs, read/write blobs, or use persistent storage on Datatailr / dt.
---

# Blob Storage on Datatailr

Datatailr blob storage is a persistent key-value store for arbitrary files and binary data. Every blob is identified by a path (e.g., `my_folder/my_file.csv`). Blobs are accessible from any job running on the platform.

## Where the data is stored

The Python SDK (`Blob`) keeps all data in one bucket, the user data bucket. The name of that bucket is the value of the platform tag `blob_storage_prefix` followed by `user-data`. For example, if the tag is `acme-`, the bucket is `acme-user-data`.

- A name that you pass to `Blob` is a path inside the user data bucket. The first part of the name is a folder, not a bucket: `blob.put("my_folder/file.csv", data)` writes to `blob://acme-user-data/my_folder/file.csv`.
- `Blob` cannot read or write other buckets.
- The `dt blob` CLI does not add the bucket. With the CLI, put the bucket name first (see [CLI](#cli)). If the user cannot find data that the SDK wrote, look in the user data bucket.
- The platform keeps data of its own in the same bucket: workflow data in the folder `<prefix>workflows/`, where `<prefix>` is the value of the tag, and distributed joblib data in the folder `joblib-pools/`. Do not write to these folders or delete them.

## Python SDK

The SDK is already installed in the workspace -- do not look for it.

```python
from datatailr import Blob

blob = Blob()
```

### Store and retrieve bytes

```python
blob.put("my_folder/greeting.txt", b"Hello, world!")
data = blob.get("my_folder/greeting.txt")  # returns bytes
```

`put` accepts `bytes` or `str` (strings are UTF-8 encoded automatically).

### Store and retrieve files

```python
blob.put_file("my_folder/model.pkl", "/local/path/model.pkl")
blob.get_file("my_folder/model.pkl", "/local/path/model_copy.pkl")
```

### List blobs

```python
files = blob.ls("my_folder/")
```

`ls` returns a list of dictionaries with the keys `name`, `size`, `last_modified` and `is_file`. `name` is the path inside the user data bucket, e.g. `my_folder/model.pkl`. Use `blob.ls("/")` to list the top of the bucket.

### Check existence

```python
if blob.exists("my_folder/model.pkl"):
    data = blob.get("my_folder/model.pkl")
```

### Delete

```python
blob.delete("my_folder/model.pkl")
```

### ACLs on blobs

By default, blobs inherit standard permissions. To set explicit ACLs:

```python
from datatailr import Blob, ACL, Permission, User, Group

blob = Blob()
blob.put("my_folder/shared.csv", data, acl=ACL({
    Permission.READ: [User("alice"), Group("analysts")],
    Permission.WRITE: [User("alice")],
}))
```

To inspect or replace the ACL of an existing blob or folder:

```python
current_acl = blob.acls("my_folder/shared.csv")
readers = current_acl.permissions[Permission.READ]   # list of User and Group

blob.set_acls("my_folder/shared.csv", ACL({
    Permission.READ: [User("alice"), Group("analysts")],
    Permission.WRITE: [User("alice")],
}))
```

- `acls` and `set_acls` take the same names as the other `Blob` methods. They add the user data bucket.
- Blobs have only the `READ` and `WRITE` permissions. `acls` returns an `ACL` with these two keys.
- `Group("dtusers")` stands for all users. If `dt blob get-acl` shows "others" access, `acls` returns this group. To give access to all users, add this group.
- `set_acls` replaces the ACL of the path. It does not add to it.

The CLI does the same with the full path (see [CLI](#cli) for `$BUCKET`):

```bash
dt blob get-acl "blob://$BUCKET/my_folder/shared.csv"
dt blob set-acl "blob://$BUCKET/my_folder/shared.csv" -u alice:rw -g analysts:r
```

A blob with no ACL stored on it can be read or changed only by administrators. `set_acls` on a blob that already has an ACL requires write permission on that ACL. Setting an ACL on a path that has none yet, including a directory, is limited to administrators. Files created under a directory inherit that directory's ACL when `put` is not given an ACL of its own. `set_acls` sets the ACL of the file when the path names a file, and the ACL of the directory when the path ends with `/` or names no file.

Only set ACLs if the user explicitly requests access restrictions. See [acl.md](../datatailr/references/acl.md) for details on the `ACL` class.

## CLI

The `dt blob` CLI provides the same operations. Use it for scripting or quick checks.

The first part of a CLI path is the bucket name. The CLI does not add the user data bucket, so build its name first:

```bash
BUCKET="$(dt tag get blob_storage_prefix)user-data"   # the bucket of the Python SDK

dt blob ls "$BUCKET/my_folder/"                              # list blobs
dt blob ls "$BUCKET/my_folder/" -r                           # recursive listing
dt blob cp local_file.csv "blob://$BUCKET/my_folder/file.csv"   # upload
dt blob cp "blob://$BUCKET/my_folder/file.csv" local_file.csv   # download
dt blob get "blob://$BUCKET/my_folder/file.txt"              # print to stdout
echo "hello" | dt blob put "$BUCKET/my_folder/hello.txt"     # pipe to blob
dt blob exists "$BUCKET/my_folder/file.csv"                  # check existence
dt blob rm "$BUCKET/my_folder/file.csv"                      # delete
```

### Safety

`dt blob rm` is destructive. Always confirm with the user before deleting blobs.

## Common patterns

### Sharing data between jobs

Any job (app, service, workflow task) can read and write blobs. This is the standard way to pass large data between jobs that don't share a DAG:

```python
# In job A (e.g., a workflow task)
from datatailr import Blob
blob = Blob()
blob.put_file("pipeline/output.parquet", "output.parquet")

# In job B (e.g., an app)
from datatailr import Blob
blob = Blob()
blob.get_file("pipeline/output.parquet", "/tmp/output.parquet")
```

For tasks within the same workflow, prefer returning values directly -- the platform handles inter-task data passing automatically (see the datatailr-deploy-workflow skill). Use blob storage only for data that needs to persist beyond a single workflow run or be shared across different jobs.

### Saving model artifacts

```python
import pickle
from datatailr import Blob

model = train_model()
blob = Blob()
blob.put("models/latest.pkl", pickle.dumps(model))
```

### Configuration files

```python
import json
from datatailr import Blob

blob = Blob()
config = json.loads(blob.get("config/app_settings.json"))
```

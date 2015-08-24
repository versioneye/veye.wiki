# Project show

## show existing projects

It fetches list of projects VersionEye is tracking for you.


```
$> veye projects list
$> veye projects --format=table
```

## show information of specific project

A `show` command expects a proper project_key, which you can from the list of already existing projects.

```
$> veye projects show rubygem_gemfile_1
$> veye projects show rubygem_gemfile_1 --format=table
```


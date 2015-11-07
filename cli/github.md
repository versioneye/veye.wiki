# Github

`Github` command includes subcommands to manage your Github repositories on VersionEye.

All subcommands expect that you had already connected your Github with your VersionEye account. Otherwise you'll get plain exception message.

## Sync

Updates your Github data - this api's resource tries to be lazy: it pulls updates only if there's no cached repositories or Github shows there's any changes on your repositories. But you can use `--force` switch to re-import all data regardless there's any changes on your repositories. Beware this command can takes time.


```
$> veye github sync
$> veye github sync --force
```

## List

`list` commands shows paginated view of your repositories.

```
$> veye github list --format=table
```

## Info

This command shows more detailed information.

```
$> veye github info versioneye/veye
$> veye github info versioneye/veye --format=table
```

## Import

`import` command takes fullname of repository and tries to import project file from that repository.  Fullname have to include the owner and the name of repository.

By default, it tries to read project file on master branch; you can use a `--branch` flag to specify the name of branch.

This command gives exception when you are trying to import already imported repository.


```
$> veye github import versioneye/veye
$> veye github import versioneye/veye --branch=dev
$> veye github import versioneye/veye --file=Gemfile.lock
```

It's the most advanced subcommands under github namespace and accepts
many commandline arguments, which may not be documented here.

If you want to see all the acceptable arguments, please type `veye github`,
which will show a help with all possible commandline arguments.

## Delete

It removes all VersionEye projects imported from the repository's branch .

```
$> veye github delete versioneye/veye
$> veye github delete versioneye/veye --branch=dev
```

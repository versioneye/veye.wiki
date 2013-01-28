You can use `me` commands to manage and access you personal data, like your profile, favorite packages and notifications.



```
$> veye me --help
```

### Personal profile

```
$> veye me

# or use different output format
$> veye me --format=table
```

### Favorite packages

```
$> veye me favorites
$> veye me --format=table favorites
$> veye me --format=table --no-pagination favorites
$> veye me --format=csv --page 3 favorites
```

###### Removing specific packages from your favorites

You need to use product subcommand unfollow for that. Visit wiki page for product command to get more information and examples.

```
$> veye products unfollow junit/junit
```


### Handling exception

###### 401 - non authorized

You need to specify your access token to access your private info. There's 2 solutions:
  1. update your key in config-file
  2. use global argument on command-line, for example:
  ```
    $> veye --api_key=2adbe1223 me
  ```
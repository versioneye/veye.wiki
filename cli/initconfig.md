# Initconfig command

After installing Veye as global gem, you may want to initialize config file to remember values of global options without appending them to commands all the time.

This command saves results into a file `.veye.rc` in your home directory. In the `veye.rc` file you can change url of VersionEye API, update your API keys, timeouts. The latter option may be required when you're dealing with slow and unstable connection.


#### Examples

```
> veye initconfig
> veye initconfig --force
``` 
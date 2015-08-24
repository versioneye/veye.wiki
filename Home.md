# Pages

## CLI Commands

#### Help

Type `veye` to see global options and see the list of commands.

Every commands supports a `--help` tag, which will show help menu and subcommands if any exists.


#### Configuration
Use these commands to manage the settings of the command line tool.

* [veye initconfig](cli/initconfig.md) - creates settings file with default global options
* [veye change_key newKey](cli/change_key.md) - saves your VersionEye Api


#### Packages

These commands makes it possible to find your favorite software packages and mark them for future notifications.

* [veye search term](cli/search.md) - find packages by term and filters

###### Info

* [veye info packageKey](cli/package_info.md) - fetch a package details


###### References

It's valuable command for every software maintainers, it helps you to find out which packages are using your library and on which version are they locked on.

* [veye references packageKey](cli/references.md) - fetch list of references


###### Notifications

You can follow software packages on VersionEye. It'll add items on to the your personal RSS feed and VersionEye knows to send a little email when new versions has been released.


1. [veye products follow prod_key](cli/follow.md) - start getting notifications about the package

2. [veye products following prod_key](cli/follow.md) - check following status

3. [veye products unfollow prod_key](cli/follow.md) - stop getting notification about the package.

#### Projects

Project commands able you check dependencies in a project file and manage projects tracked on VersionEye.

* [veye check path/to/file.clj](cli/project_check.md) - check dependencies & licenses without notifications

* [veye projects upload path/to/file.clj](cli/project_upload.md) - check dependencies and licenses with notifications, badges, collaboration etc.

* [veye projects update project_key path/to/file](cli/project_upload.md) - update the project file on the VersionEye

* [veye projects list](cli/project_show.md) - view your projects on the VersionEye

* [veye projects info projectkey](cli/project_show.md) - detailed information of your project

* [veye projects licenses projectkey](cli/project_license.md) - detailed information of licenses in your project file

* [veye projects delete project_key](cli/project_delete.md) - remove the project from VersionEye permanently
        

#### Github

Github commands able you import projects from your Github repository and manage them via command line.

* [veye github sync](cli/github.md) - fetch your Github repositories
* [veye github list](cli/github.md) - view Github repositories for an connected account
* [veye github import reponame](cli/github.md) - create new project
* [veye github info reponame](cli/github.md) - check a repository details
* [veye github delete reponame](cli/github.md) - remove all project imported from a repository.


#### User

* [veye me](cli/user_me.md) - check your account's info
* [veye me favorites](cli/user_me.md) - retrieve a list of favorited packages


## API

Since release `v0.1` it's possible to use **Veye** as ruby api-client. 

Usage:

1. include Veye into Gemfile dependencies
2. require `veye/api` which imports API related functions.
3. call `Veye::API::Service.ping`

Also check [Veye cookbook](), which have some practical examples.

* [API reference docs]()


## Recipes
[Veye Cookbook]() is open-source cookbook which includes recipes for more tasty Continuous Updating.

1. [Recipes with jQ](jq-recipes.md)
2. [Recipes with AWK]()
3. [Recipes with API]()
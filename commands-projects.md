Handle your projects

###### List projects

Shows your current and active projects on VersionEye's server.

```
  $> veye projects list
  
  #or use other output format
  $> veye projects format=table list
```

###### Show project data

Shows project informations about dependencies and versions.

```
  $> veye projects show <project_key>
  $> veye projects format=table show <project_key>
```

###### Upload new project

You can create new project by uploading project file.

```
  $> veye projects upload files/maven-1.0.1.pom
```

###### Remove project file

```
  $> veye projects delete <project_key>
```
# follow

Follow command may look strange at first. I think its' biggest value lies how you can pick items into your notifications feed ( *email or RSS* ) without uploading your project files. 

Usually, it's case for frontend libraries or packages are hosted on Github, but are not accessible via package managers.

Product key is a combination of main language of package manager and product key: `<language>/<product_key>` .

#### Examples

```
$> veye products follow clojure/ztellman/aleph
$> veye products unfollow clojure/ztellman/aleph
$> veye products following clojure/ztellman/aleph
```
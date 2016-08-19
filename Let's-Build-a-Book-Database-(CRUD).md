In this tutorial, we'll be building a very simple CRUD based book catalog/repository. At the end of this tutorial you should hopefully have some appreciation of how to build applications with Conskit.


### Step 1: Creating and Running the project
Let's get started by creating a new project using the [ck_app](https://github.com/conskit/ck_app) lein template:

```
lein new ck_app bookdb
```
Start a REPL and run the application
```
cd bookdb
lein repl
...
user=> (reset)
```
You should see output similar to the following:
```
:reloading (bookdb.main bookdb.services.socket bookdb.core bookdb.core-test user)
2016-08-16 10:04:30,461 INFO  [c.core] Initializing Action Registry
2016-08-16 10:04:30,478 INFO  [b.core] Initializing Application
2016-08-16 10:04:30,487 INFO  [c.m.flyway] Migrating Database using Flyway
2016-08-16 10:04:30,515 INFO  [o.f.c.i.u.VersionPrinter] Flyway 4.0.3 by Boxfuse
2016-08-16 10:04:30,842 INFO  [o.f.c.i.d.DbSupportFactory] Database: jdbc:h2:file:./demo (H2 1.4)
2016-08-16 10:04:30,885 INFO  [o.f.c.i.c.DbValidate] Successfully validated 1 migration (execution time 00:00.005s)
2016-08-16 10:04:30,894 INFO  [o.f.c.i.m.MetaDataTableImpl] Creating Metadata table: "PUBLIC"."schema_version"
2016-08-16 10:04:30,906 INFO  [o.f.c.i.c.DbMigrate] Current version of schema "PUBLIC": << Empty Schema >>
2016-08-16 10:04:30,906 INFO  [o.f.c.i.c.DbMigrate] Migrating schema "PUBLIC" to version 01 - create account table
2016-08-16 10:04:30,918 INFO  [o.f.c.i.c.DbMigrate] Successfully applied 1 migration to schema "PUBLIC" (execution time 00:00.025s).
2016-08-16 10:04:30,924 INFO  [b.s.socket] Initializing Socket Service
Figwheel: Starting server at http://0.0.0.0:3449
Figwheel: Watching build - dev
Figwheel: Cleaning build - dev
Compiling "resources/public/js/compiled/app.js" from ["src/cljs" "dev/cljs"]...
Successfully compiled "resources/public/js/compiled/app.js" in 39.277 seconds.
2016-08-16 10:05:10,491 INFO  [c.core] Starting Action Registry
2016-08-16 10:05:10,513 INFO  [c.routing] Starting Router
2016-08-16 10:05:10,515 INFO  [c.react-server] Starting React Server Rendering Service
2016-08-16 10:05:10,518 INFO  [c.server] Starting Web server on port 8080
2016-08-16 10:05:10,519 INFO  [b.core] Start Application
2016-08-16 10:05:10,520 INFO  [b.s.socket] Starting Socket Service
```

The `(reset)` command starts all our services as well as figwheel for continuous compilation/refresh of our clojurescript.

You can now browse to `localhost:8080` where you should see:

[[images/ck_app_initial_page.png]]


### Step 2: Prepping The UI

At this point you should open the project in your favorite editor/IDE. Sticking with Conskit's [guidelines](https://github.com/conskit/conskit/wiki/Guidelines), we will be building every aspect of this application using a UI driven approach. We'll be using the following theme as base:

https://startbootstrap.com/template-overviews/bare/

1. Download the theme
2. Copy the files `bootstrap.min.js` and `jquery.js` to the `resources/public/js/` folder in `bookdb`
3. Create a folder named `fonts` and `css` under `resources/public` then copy the all the fonts from the theme along with `bootstrap.min.css` to the respective directory.

To include these assets within our html we'll be editing our `core.clj` located at `src/clj/bookdb/`. There's a lot going on in this namespace but let's focus on the the very first function in the file: `template`

```clojure
(defn template
  [rendered-html meta state]
  (h/html5
    [:head
     [:meta {:charset "utf-8"}]
     (h/include-css "/css/bootstrap.min.css") ;; <=== |include bootstrap css|
     [:title (:title meta)]]
    [:body
     [:div#app rendered-html]
     [:script#app-state {:type "application/edn"} state]
     (h/include-js "/js/compiled/app.js")
     (h/include-js "/js/bootstrap.min.js")  ;; <=== |include boostrap js|
     [:script "bookdb.core.init()"]]))
```

So as seen above we've added our js and css to the hiccup based template. To get a better understanding of the structure of the template and the purpose of this function, see the documentation for [ck.react-server](https://github.com/conskit/ck.react-server). 

In addition to the above we also need to provide a way for our assets to be served by the web server. If we shift our focus further down the same `bookdb.core` namespace you'll notice that we have controller defined called `main-ctrlr`. There are a couple actions defined within this controller but the most important one at the moment is the `scripts` action:

```clojure
...
(action
    ^{:route #"/js.*"}
    scripts
    [req]
    (r/resource-response (:uri req) {:root "public"}))
```

It has a single annotation that specifies its route which captures any URL that starts with `"/js"` e.g. `/js/bootstrap.min.js`. In order to serve our CSS and fonts we need to provide similar actions for them as well. To the same controller add the following actions:

```clojure
(action
    ^{:route #"/css.*"}
    styles
    [req]
    (r/resource-response (:uri req) {:root "public"}))

(action
    ^{:route #"/fonts.*"}
    fonts
    [req]
    (r/resource-response (:uri req) {:root "public"}))
```



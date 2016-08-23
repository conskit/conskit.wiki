In this tutorial, we'll be building a very simple CRUD based book catalog/repository. At the end of this tutorial you should hopefully have some appreciation of how to build applications with Conskit.

- [Step 0: Info](#step-0-info)
- [Step 1: Creating and Running the project](#step-1-creating-and-running-the-project)
- [Step 2: Prepping The UI](#step-2-prepping-the-ui)
- [Step 3: Menu/Navigation](#step-3-menunavigation)
- [Step 4: Listing the Books](#step-4-listing-the-books)
- [Step 5: Creating new Books](#step-5-creating-new-books)
- [Step 6: Updating Books](#step-6-updating-books)
- [Step 7: Deleting Books](#step-7-deleting-books)
- [Step 8: Enhance the application to a SPA/MPA Hybrid](#step-8-enhance-the-application-to-a-spampa-hybrid)
- [Step 9: Package for production](#step-9-package-for-production) 


### Step 0: Info

- Throughout this tutorial, where code snippets are shown, I've tried to indicate extacly where has changed through the use of this comment: `;; <== here`
- Whenever new components/functions are introduced, I don't specify in what order they should be defined. It is up to you to ensure that components/functions are defined such that they can be available to other components/functions that depend on them.
- This tutorial requires JDK 1.8+
- You can find the completed source code for this tutorial at https://github.com/conskit/bookdb
- The tutorial assumes moderate familiarity with [reagent](https://reagent-project.github.io), [re-frame](https://github.com/Day8/re-frame), [sente](https://github.com/ptaoussanis/sente) and [hugsql](hugsql.org)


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
     (h/include-js "/js/jquery.js")   ;; <=== |include jquery js|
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

It has a single annotation that specifies its route which captures any URL that starts with `"/js"` e.g. `/js/bootstrap.min.js` (see [ck.routing](https://github.com/conskit/ck.routing) to understand how routing works). In order to serve our CSS and fonts we need to provide similar actions for them as well. To the same controller add the following actions:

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

Similarly if you wanted to add support for images or some other kind of resource you would create a similar action in your controller with the appropriate route.

After you've added the actions to the controller then we're done setting up the UI. Head back to the repl we started in **Step 1** and run the `(reset)` command again. 

When you refresh the page at `localhost:8080` there should be a subtle change in the font on the page and if you inspect the page using your browser's dev tools you find that our new assets are being served successfully.


### Step 3: Menu/Navigation

Let's move on to the menu. We will have only 2 pages in our book application: the root page (`/`) will display all our books and provide functionality for manipulating them. The second page will provide a for for creating new book entries.

Lets move over the navbar from our downloaded theme. The [lein template](https://github.com/conskit/ck_app) provides support out-the-box for [re-frame](https://github.com/Day8/re-frame). So we will be creating our views using [reagent](https://reagent-project.github.io/) style react components. 

I've found this online converter to be invaluable when transferring components from html themes to  reagent: http://htmltohiccup.herokuapp.com/. it's not perfect as `style` attributes convert to strings instead of maps but that's relatively easy to adjust afterwards or avoid by stricly using stylesheets.

Here's what our nav bar looks like after conversion:

```clojure
[:nav.navbar.navbar-inverse.navbar-fixed-top
  {:role "navigation"}
  [:div.container
   [:div.navbar-header
    [:button.navbar-toggle
     {:data-target "#bs-example-navbar-collapse-1",
      :data-toggle "collapse",
      :type "button"}
     [:span.sr-only "Toggle navigation"]
     [:span.icon-bar]
     [:span.icon-bar]
     [:span.icon-bar]]
    [:a.navbar-brand {:href "#"} "Start Bootstrap"]]
   [:div#bs-example-navbar-collapse-1.collapse.navbar-collapse
    [:ul.nav.navbar-nav
     [:li [:a {:href "#"} "About"]]
     [:li [:a {:href "#"} "Services"]]
     [:li [:a {:href "#"} "Contact"]]]]]]
```

Let's modify this a bit to fit our book database context:

```clojure
[:nav.navbar.navbar-inverse.navbar-fixed-top
  {:role "navigation"}
  [:div.container
   [:div.navbar-header
    [:button.navbar-toggle
     {:data-target "#bs-example-navbar-collapse-1",
      :data-toggle "collapse",
      :type "button"}
     [:span.sr-only "Toggle navigation"]
     [:span.icon-bar]
     [:span.icon-bar]
     [:span.icon-bar]]
    [:a.navbar-brand {:href "/"} "Book Database"]] ;; Changed here
   [:div#bs-example-navbar-collapse-1.collapse.navbar-collapse
    [:ul.nav.navbar-nav
     [:li [:a {:href "/create"} "Create"]]]]]] ;; and here
```

Alright, so now we're ready to create our reagent component and add it to our page. Open the `src/cljs/bookdb/views.cljs` file in your editor/ide. There should be a couple of components already present. Lets add our menu and call it `nav`.

```clojure
(defn nav []
 [:nav.navbar.navbar-inverse.navbar-fixed-top
  {:role "navigation"}
  [:div.container
   [:div.navbar-header
    [:button.navbar-toggle
     {:data-target "#bs-example-navbar-collapse-1",
      :data-toggle "collapse",
      :type "button"}
     [:span.sr-only "Toggle navigation"]
     [:span.icon-bar]
     [:span.icon-bar]
     [:span.icon-bar]]
    [:a.navbar-brand {:href "/"} "Book Database"]]
   [:div#bs-example-navbar-collapse-1.collapse.navbar-collapse
    [:ul.nav.navbar-nav
     [:li [:a {:href "/create"} "Create"]]]]]])
```

Next, we'll add another component `page-container` that will keep common page elements such as our `nav` while changing the page content based on its argument:

```clojure
(defn page-container [content]
  [:div#page-wrapper {:style {:padding-top "70px"}} ;; offset to account for fixed nav
   [nav]
   [:div.container
    [content]]])
```

Finally we'll use our `page-container` within the `main-panel` component as follows:

```clojure
(defn main-panel []
  (let [page (re-frame/subscribe [:current-page])]
    (fn []
      (let [content (@page pages)]
        [page-container content])))) ;; Added it here. `content` is now an argument
```

Save your changes and your browser page should automatically update (thanks to the magic of Figwheel) to look like this:

[[images/bookdb-added-nav.png]]

Now that our menu has been added to the UI, we can now move to the backend and determine what actions or other functions need to be modified to support navigation. If you click the **"Create"** menu you'll notice that it just shows _"Not Found"_, so we need to setup that page.

Let's move back to our `src/clj/bookdb/core.clj` file and specifically the `main-ctrlr` controller. There are three more actions that have `:route` annotations defined on them: `hello-world`, `hello-page` and `not-found`. There is also another annotation `:react-server-page` on all three of these same actions. It is used to mark actions that should be wrapped with an interceptor that knows how to return whats needed to render a page (details at [ck.react-server](https://github.com/conskit/ck.react-server)).

`not-found` as its name suggests is a catch-all action that will render a particular page if the route provided by the request is not found.

`hello-world` is our root page and `hello-page` is simply just another page used to demonstrate navigation out-of-the-box in [ck_app](https://github.com/conskit/ck_app).

Rename the `hello-world` and `hello-page` actions to `book-list` and `book-create` respectively and changed the `:route` for `book-create` to `/create`:

```clojure
  (action
    ^{:route "/"
      :react-server-page {:title "bookdb"
                          :template-fn template}}
    book-list ;; <== here
    [req]
    [:ck.react-server/ok (first (get-first-account))])
  (action
    ^{:route "/create" ;; <== here
      :react-server-page {:title "Create | bookdb" ;; <== here
                          :template-fn template}}
    book-create ;; <== here
    [req]
    [:ck.react-server/ok {:message "Hello There"}])
```

You can ignore the return value for now. Bring up your REPL and `(reset)` your application and refresh the browser page.

Oops! we're now seeing just a white screen. What happened to our page(s)?

This happened because we changed the names of our actions. If you go back to the `src/cljs/bookdb/views.cljs` file you should see a `pages` var with a map of page ids/keywords an their corresponding reagent components. Lets update this map with our new names and see if that helps:

```clojure
(def pages
  {:bookdb.core/book-list home ;; <== here
   :bookdb.core/book-create page ;; <== here
   :ck.react-server/not-found not-found})
```

Save your file and voila! our page is back up and if you click "Create" it navigates to our second page.

### Step 4: Listing the Books 

Now that we've setup our navigation, it's time to start looking at the book listing. We'll be using [Jquery DataTables](https://datatables.net/) to display the listing.

1. [Download](https://www.datatables.net/download/download) the latest version of the library
2. Copy the appropriate CSS and JS files to their corresponding `resources/public` directory
3. Include theses CSS and JS files in your `template` function in `bookdb.core` as done in **Step 1**
4. Create an `images` directory in `resources/public` folder
5. Copy the images from Datatables to the directory above and create another action in `main-ctrlr` that handles images similar to the action for CSS, JS and fonts as seen in **Step 1**.
6. `(reset)` the application.

All the necessary assets/resources should be available to us now. We'll now create the table. 

In the `src/cljs/bookdb/views.cljs` file. Lets add a reference to reagent.core in the namespace section:

```clojure
(ns bookdb.views
    (:require [re-frame.core :as re-frame]
              [reagent.core :as reagent])) ;; <== here
```

Next, we'll add a new component called `table` that will encapsulate our DataTable:

```clojure
(defn table []
  (reagent/create-class
    {:component-did-mount #(.DataTable (js/$ (reagent/dom-node %)))
     :reagent-render (fn []
                       [:table.table.table-striped.table-bordered
                        {:cell-spacing "0" :width "100%"}
                        [:thead>tr
                         [:th "Book Id"]
                         [:th "Book Name"]
                         [:th "Author"]
                         [:th "Actions"]]
                        [:tbody]])}))
```
 And finally, add this new component to the page by modifying the `home` component only show the table:
 
 ```clojure
 (defn home []
  (let [name (re-frame/subscribe [:name])]
    (fn []
      [table])))
 ```
 
 Once you save the changes, thats it! The table should now show up on your webpage like this:
 
 [[images/bookdb-table-added.png]]
 
 Lets add some data! [ck_app](https://github.com/conskit/ck_app) comes with minimal database support through the combination of [ck.migrations](https://github.com/conskit/ck.migrations), [hugsql](https://github.com/layerware/hugsql) and [h2](http://www.h2database.com/html/main.html).
 
_ck.migrations_, as it's namesake suggests, handles database migrations/evolutions while _hugsql_ is used to query the database. When we first started this application with the `(reset)` command, an initial migration was done which created a new file-based _h2_ database: `demo`, created a single table called `account` and inserted a single record. All the related scripts are located in `resources/db/`. We'll continue using _h2_ as our database for the tutorial but if you want to use another database, its a simple matter of adding the jdbc driver for the database to your `project.clj` and updating the configuration at `dev-resources/config.conf`:

Delete the existing database file: `demo.mv.db` as well as the script located in `resources/db/migration`. Create a new migration script called `01__create_book_table.sql` in `resources/db/migration` and add the following contents:

```sql
create table book (
  book_id   int primary key auto_increment not null,
  book_name varchar(200)                   not null,
  author    varchar(200)                   not null,
);

insert into book (book_name, author) values ('To Kill a Mockingbird', 'Harper Lee');
insert into book (book_name, author) values ('Pride and Prejudice', 'Jane Austen');
insert into book (book_name, author) values ('Animal Farm', 'George Orwell');
insert into book (book_name, author) values ('The Book Thief', 'Markus Zusak');
```

`(reset)` the application and refresh the browser. You should see a error indicating that the table `account` does not exist however, the database should have been created. This happens because in our `bookdb.core` clojure file we use _hugsql_ to load script located at `resources/db/sql/account.sql` that has a query that still references the `account` table. Remove this script and create a new one called `book.sql` in the same folder with the following:

```sql
-- :name get-books
-- :doc Gets all the books
select * from book;
```

Next we will have to make some changes in `bookdb.core`.

1. In the `service` located at the bottom of the file where `register-bindings!` is being called, change the first argument to `map-of-db-bindings` from `"db/sql/account.sql"` to `"db/sql/book.sql"`
2. In the `main-ctrlr` there is a binding called `get-first-account` that should be replace with `get-books`
3. Similarly the use of `get-first-account` in the `book-list` action `(first (get-first-account))` should be substituted for `(get-books)`
4. `(reset)`

The error should now be gone and our `get-books` binding will provide a list of books for us from the database as a part of the action return value.

Let's return to the frontend and add this data to our table. In the `src/cljs/bookdb/views.cljs` file, let's add an argument to the table component and render the books.

```clojure
(defn table [books] ;; <== here
  (reagent/create-class
    {:component-did-mount #(.DataTable (js/$ (reagent/dom-node %)))
     :reagent-render (fn []
                       [:table.table.table-striped.table-bordered
                        {:cell-spacing "0" :width "100%"}
                        [:thead>tr
                         [:th "Book Id"]
                         [:th "Book Name"]
                         [:th "Author"]
                         [:th "Actions"]]
                        [:tbody
                         (for [{:keys [book_id book_name author]} @books] ;;<== here
                           ^{:key book_id} [:tr
                                            [:td book_id]
                                            [:td book_name]
                                            [:td author]
                                            [:td ""]])]])}))
```

Next, we need to pass the actual list of books to the table component. To do this we'll need to modify a [re-frame subscription](https://github.com/Day8/re-frame#subscribe) in the `src/cljs/bookdb/subs.cljs file`. Change the subscription for `:name` to `:all-books` and modify the function as follows:

```clojure
(re-frame/register-sub
 :all-books  ;; <== here
 (fn [db]
   (reaction (get-in @db [1 :data])))) ;; <== here
```

Finally, we modify the `home` component in `views.cljs` to subscribe to `:all-books` and pass the value to the `table` component:

```clojure
(defn home []
  (let [all-books (re-frame/subscribe [:all-books])] ;; <== here
    (fn []
      [table all-books]))) ;; <== here
```

Bring up your browser after saving all the changes and you should see your table with your data like this:

[[images/bookdb-data-added-to-table.png]]

### Step 5: Creating new Books

In the previous section we seeded our database with a couple of books to fill our table. The user, however, most likely will not have access to your database to execute queries or they may not even be privy to SQL at all. So, we need to provide a way for books to be added from the application and that's the purpose of our **_Create_** page. At the moment it only displays the message `Hello from another page`. Let's fix that.

To build our form we'll make use of the [reagent-forms](https://github.com/reagent-project/reagent-forms) library. In the `views.cljs` file, add `[reagent-forms.core :refer [bind-fields]]` and add the following components at the top of the file:

```clojure
(defn row [label input]
  [:div.row
   [:div.col-md-6
    [:div.form-group
     [:label label]
     input]]])

(def form-template
  [:div
   (row "Book name" [:input.form-control {:field :text :id :book_name}])
   (row "Author" [:input.form-control {:field :text :id :author}])])
   
(defn book-form [data command]
  (let [doc (reagent/atom data)]
    [:div
     [bind-fields form-template doc]
     [:button.btn.btn-default {:type "submit" :on-click #(re-frame/dispatch [command @doc])} "Submit"]]))
```

Next, modify the `page` component to look like:

```clojure
(defn page []
  [book-form {} :create-book])
```

This should display our form immediately after saving the changes. Notice we are dispatching a [re-frame event](https://github.com/Day8/re-frame#what-are-events) called `:create-book` with the form data: `@doc` as an argument. We need to create a handler for that event in `handlers.cljs`:

```clojure
(re-frame/register-handler
  :create-book
  [config/standard-middlewares]
  (fn [db [data]]
    (let [{:keys [send-fn]} @routing/sente-client]
      (send-fn [:bookdb.actions/create-book data]
               5000
               (fn [reply]
                 (when (= 1 reply)
                   (set! js/location.href "/")))))
    db))
```

In our handler we make use of [sente](https://github.com/ptaoussanis/sente), a websocket client, to send the command `:bookdb.actions/create-book` with the data from the form to the server and then redirect back to the home page, which means we need to create that action on the serverside. Create a new file `actions.clj` under `src/clj/bookdb` with the namespace `bookdb.actions`.

```clojure
(ns bookdb.actions
  (:require [conskit.macros :refer [defcontroller action]]))
```

In this namespace we'll create a controller `crud-ctrlr` with our action `create-book`

```clojure
(defcontroller
  crud-ctrlr
  []
  (action
    ^{:socket true}
    create-book
    [data]
    ;;.....TBD
    ))
```

The `^{:socket true}` annotation was added to signify that this action will be available as a command for _sente's_ websocket call (To learn more about how sente integrates with the application, view the `bookdb.services.socket` namespace). Lets define the action body.

We will need a function that will persist the data in the database for us. Let's revisit our `book.sql` script under `resources/db/sql` and add a new query:

```sql
-- :name create-new-book! :! :n
-- :doc Creates a new book record
insert into book (book_name, author) values (:book_name, :author);
```

And just like that, a new binding is available to us called `create-new-book!` that will run that query.

```clojure
(defcontroller
  crud-ctrlr
  [create-new-book!]
  (action
    ^{:socket true}
    create-book
    [data]
    (create-new-book! data))) ;; <== here
```

Our new controller needs to be registered. Head back to `bookdb/core.clj` and add the controller to the service. You'll have to reference that new namespace as well.

```clojure
(ns bookdb.core
  ...
  [bookdb.actions :refer [crud-ctrlr]))

;; In the service:  
...
(register-controllers! [main-ctrlr crud-ctrlr])
...
```

To account for the added _reagent-forms_ library the REPL will have to be restarted then `(reset)` the application and if there are no errors then we should be good to go! You can now create new books with the form and they will appear in the list on the homepage.

### Step 6: Updating Books

It is typical in most crud applications to use the same form for both creating and updating records. We'll do that here but instead of creating or navigating to another page we'll show the form on a modal. To achieve this we'll make use of the [reagent-modals](https://github.com/Frozenlock/reagent-modals) library. add it to your `project.clj`, restart the REPL and `(reset)` the application.

Next, in the `views.cljs` file, we'll create a modal component called `update-modal`:

```clojure
(defn update-modal [book]
  [:div.modal-content
   [:div.modal-header
    [:h4 "Update Book"]]
   [:div.modal-body
    [book-form book :update-book]]])
```

As you can see, the component expects a book instance and makes used of the same `book-form` component created in **Step 5**.

Now we need to create a "trigger" for the modal which, in this case, will be buttons on our book list table. Modify the `table` component as follows:

```clojure
(defn table [books]
...
 (for [{:keys [book_id book_name author] :as book} @books] ;; <== here
   ^{:key book_id} [:tr
                    [:td book_id]
                    [:td book_name]
                    [:td author]
                    [:td
                     [:button.btn.btn-default  ;; <== here
                       {:on-click #(reagent-modals/modal! [update-modal book])} 
                       "Update"] 
                     " "
                     [:button.btn.btn-default "Delete"]]])]])})) ;; <== here
```

We've added 2 buttons to each row "Update" and "Delete". Deleting will be handled in the next section. Once the "Update" button is clicked a call to our modal is made and it should show with the data relevant to the row that was chosen. The event that will dispatched when the submit button on the modal is clicked is `:update-book`. So we need to create a handler for that event

```clojure
(re-frame/register-handler
  :update-book
  [config/standard-middlewares]
  (fn [db [data]]
    (let [{:keys [send-fn]} @routing/sente-client]
      (send-fn [:bookdb.actions/update-book data]
               5000
               (fn [reply]
                 (when (= 1 reply)
                   (set! js/location.href "/")))))
    db))
```

It's almost identical to its cousin `:create-book`. The only difference is the action being called on the serverside: `:bookdb.actions/update-book`, which we need to actually create an action for.

In the `bookdb.actions` namespace add the `update-book` action to our `crud-ctrlr` controller:

```clojure
(defcontroller
  crud-ctrlr
  [create-new-book! update-book!]
  (action
    ^{:socket true}
    create-book
    [data]
    (create-new-book! data))
  (action
    ^{:socket true}
    update-book
    [data]
    (update-book! data)))
```

Once again this is another socket accessible action and we've added another binding called `update-book!` that it makes use of. Define the binding in the `book.sql` file as:

```sql
-- :name  update-book! :! :n
-- :doc Updates an existing book record
update book
set book_name = :book_name, author = :author
where book_id = :book_id
```

`(reset)` the application and updating books should now work as expected.

### Step 7: Deleting Books

In the previous step, we made use of a modal to facilitate updating records. We'll be reusing that same facility to display a confirmation when deleting a book. Lets get started creating our confirmation modal:

```clojure
(defn delete-confirm-modal [book]
  [:div.modal-content
   [:div.modal-header
    [:h4 "Delete Book"]]
   [:div.modal-body
    "Are you sure you want to delete " [:strong (:book_name book)] "?"]
   [:div.modal-footer
    [:button.btn.btn-default {:on-click #(reagent-modals/close-modal!)} "Cancel"]
    [:button.btn.btn-primary 
      {:on-click #(re-frame/dispatch [:delete-book book])} "Confirm"]]])
```

Next we'll modify the "Delete" button on the table rows to display this modal:

```clojure
[:button.btn.btn-default {:on-click #(reagent-modals/modal! [delete-confirm-modal book])} "Delete"]
```

So if "Cancel" clicked we simply close the modal. When "Confirm" is clicked we dispatch an event `:delete-book` which has a handler that looks like this:

```clojure
(re-frame/register-handler
  :delete-book
  [config/standard-middlewares]
  (fn [db [data]]
    (let [{:keys [send-fn]} @routing/sente-client]
      (send-fn [:bookdb.actions/delete-book data]
               5000
               (fn [reply]
                 (when (= 1 reply)
                   (set! js/location.href "/")))))
    db))
```

that calls the following action:

```clojure
(action
    ^{:socket true}
    delete-book
    [data]
    (delete-book! data))
```

Where `delete-book!` is a binding that's defined in `book.sql` as:

```sql
-- :name  delete-book! :! :n
-- :doc Deletes an existing book record
delete from book where book_id = :book_id;
```

### Step 8: Enhance the application to a SPA/MPA Hybrid

Our application is essentially complete and could be deployed as-is, however, it currently loads every page from the server when navigating which ends up being wasteful/taxing as it has to load all the javascript and css assets for each page. Lets fix this.

The ck_app template provides a _re-frame_ handler for an event called `:change-page` which simply needs to be provided with a page/action id, data that you want to past to the page request and some optional state modifiers which will modify the global page state once the request is complete. With these arguments it fetches what's required for the page and renders it in-place without a reload.

Let's try this with our page menu items:

```
(defn nav []
 [:nav.navbar.navbar-inverse.navbar-fixed-top
  {:role "navigation"}
  [:div.container
   [:div.navbar-header
    [:button.navbar-toggle
     {:data-target "#bs-example-navbar-collapse-1",
      :data-toggle "collapse",
      :type "button"}
     [:span.sr-only "Toggle navigation"]
     [:span.icon-bar]
     [:span.icon-bar]
     [:span.icon-bar]]
    [:a.navbar-brand {:href "/" :on-click #(do (re-frame/dispatch [:change-page :bookdb.core/book-list])
                                               (doto %
                                                 (.preventDefault)
                                                 (.stopPropagation)))} "Book Database"]]
   [:div#bs-example-navbar-collapse-1.collapse.navbar-collapse
    [:ul.nav.navbar-nav
     [:li [:a {:href "/create" :on-click #(do (re-frame/dispatch [:change-page :bookdb.core/book-create])
                                              (doto %
                                                  (.preventDefault)
                                                  (.stopPropagation)))} "Create"]]]]]])
```

If you save the changes and do a browser refresh then when you click on the "Create" link it should transition to the page seamlessly and should be the same when the home link ("Book Database") is clicked. Notice that we leave the `href` on the link. This is to facilitate situations were javascript isn't enabled (e.g. a web crawler). It would be very tedious to have to type this for every link, so the template comes with a helper called `link-to-page` found in the `bookdb.routing` clojurescript namespace:

```clojure
(link-to-page [url label data? class?])
```

Here it is in use:

```clojure
(defn nav []
 [:nav.navbar.navbar-inverse.navbar-fixed-top
  {:role "navigation"}
  [:div.container
   [:div.navbar-header
    [:button.navbar-toggle
     {:data-target "#bs-example-navbar-collapse-1",
      :data-toggle "collapse",
      :type "button"}
     [:span.sr-only "Toggle navigation"]
     [:span.icon-bar]
     [:span.icon-bar]
     [:span.icon-bar]]
    (link-to-page "/" "Book Database" nil "navbar-brand")] ;; <== here
   [:div#bs-example-navbar-collapse-1.collapse.navbar-collapse
    [:ul.nav.navbar-nav
     [:li (link-to-page "/create" "Create")]]]]]) ;; <== here
```

We only have 2 pages in this application so there isnt much else for us to "link" to but in most of our handlers we manually navigated to the home-page using javascript's `location` object. You can change these out as well.

```clojure
(re-frame/register-handler
  :create-book
  [config/standard-middlewares]
  (fn [db [data]]
    (let [{:keys [send-fn]} @routing/sente-client]
      (send-fn [:bookdb.actions/create-book data]
               5000
               (fn [reply]
                 (when (= 1 reply)
                   (re-frame/dispatch [:change-page :bookdb.core/book-list])))))
    db))

(re-frame/register-handler
  :update-book
  [config/standard-middlewares]
  (fn [db [data]]
    (let [{:keys [send-fn]} @routing/sente-client]
      (send-fn [:bookdb.actions/update-book data]
               5000
               (fn [reply]
                 (when (= 1 reply)
                   (reagent-modals/close-modal!)
                   (re-frame/dispatch [:change-page :bookdb.core/book-list])))))
    db))

(re-frame/register-handler
  :delete-book
  [config/standard-middlewares]
  (fn [db [data]]
    (let [{:keys [send-fn]} @routing/sente-client]
      (send-fn [:bookdb.actions/delete-book data]
               5000
               (fn [reply]
                 (when (= 1 reply)
                   (reagent-modals/close-modal!)
                   (re-frame/dispatch [:change-page :bookdb.core/book-list])))))
    db))
```

### Step 9: Package for production

Now that our application is feature complete and has been setup for progressive enhancement, we can now deploy it into production simply by creating an uberjar using leiningen and running it with the config files. Before that we need to supply the clojurescript `:advanced` compiler with an `externs.js` file to indicate the objects that will be provided by third parties. Create the `externs.js` file in the root of the project with:

```javascript
var $ = function(){};
$.DataTable = function(){};
```
Then, add it to the uberjar profile of your `project.clj` file
```clojure
:uberjar {:hooks     [leiningen.cljsbuild]
       :main      bookdb.main
       :aot       [bookdb.main]
       :cljsbuild {:jar true
                   :builds
                        {:min {:source-paths ["src/cljs"]
                               :compiler     {:main            bookdb.core
                                              :output-to       "resources/public/js/compiled/app.js"
                                              :optimizations   :advanced
                                              :externs          ^:replace ["externs.js"]  ;; <== here
                                              :closure-defines {
                                                                bookdb.config/DEBUG! false}
                                              :pretty-print    false}}}}}

```

Finally, run the following commands to create the jar:

```
lein clean
lein uberjar
```

and run it like this:

```
java -jar target/bookdb-0.1.0-SNAPSHOT-standalone.jar -b dev-resources/bootstrap.cfg -c dev-resources/prod.conf
```

Your output should looks similar to:

```
22:13:06.118 [main] INFO  bookdb.main - Starting Application
2016-08-22 22:13:15,054 INFO  [c.core] Initializing Action Registry
2016-08-22 22:13:15,055 INFO  [b.s.socket] Initializing Socket Service
2016-08-22 22:13:15,067 INFO  [b.core] Initializing Application
2016-08-22 22:13:15,078 INFO  [c.m.flyway] Migrating Database using Flyway
2016-08-22 22:13:15,086 INFO  [o.f.c.i.u.VersionPrinter] Flyway 4.0.3 by Boxfuse
2016-08-22 22:13:15,217 INFO  [o.f.c.i.d.DbSupportFactory] Database: jdbc:h2:file:./demo (H2 1.4)
2016-08-22 22:13:15,281 INFO  [o.f.c.i.c.DbValidate] Successfully validated 1 migration (execution time 00:00.008s)
2016-08-22 22:13:15,292 INFO  [o.f.c.i.c.DbMigrate] Current version of schema "PUBLIC": 01
2016-08-22 22:13:15,293 INFO  [o.f.c.i.c.DbMigrate] Schema "PUBLIC" is up to date. No migration necessary.
2016-08-22 22:13:15,298 INFO  [c.core] Starting Action Registry
2016-08-22 22:13:15,313 INFO  [b.s.socket] Starting Socket Service
2016-08-22 22:13:15,317 INFO  [c.react-server] Starting React Server Rendering Service
2016-08-22 22:13:15,318 INFO  [c.routing] Starting Router
2016-08-22 22:13:15,321 INFO  [c.server] Starting Web server on port 8080
2016-08-22 22:13:15,342 INFO  [b.core] Start Application
```

Visit `localhost:8080` in your browser to view the application. It will take a litte time to start initially and you may even see an exception thrown by _hugsql_ but simply refreshing after the exception should bring up the application.

If the application came up then you're probably wondering whats the difference and the truth is that there isn't much on the surface that's different (even the config files: `config.conf` and `prod.conf` aren't much different) but there's a hidden optimization that's provided by [ck.react-server](https://github.com/conskit/ck.react-server) through the use of Java's own [nashorn engine](http://openjdk.java.net/projects/nashorn/): the reagent/re-frame application is actually rendered on the server instead of on the client. Evidence of this can be see if you view the source of the page in production vs development.

### Final Remarks

I hope this tutorial provided some insight as to what is possible using Conskit and its various modules. Please don't hesitate to [raise an issue](https://github.com/conskit/conskit/issues/new) if any glaring issues popup 




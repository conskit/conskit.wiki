If someone wanted to simplify/define Conskit into a single statement, it would be "a map of actions" and they would be correct everytime. At its heart, behind all the macros and services, Conskit builds a map of actions that conforms to the record below:

```clojure
(defrecord ActionInstance [metadata f]
  Action
  (invoke [_ request]
    (f request)))
  
  ; map looks like:
  {:action1 ActionInstance
   :action2 ActionInstance}
```

## Actions
So an instance of an action is simply a function with acompanying metadata. Actions are Invokable through the `Action` protocol:

```clojure
(defprotocol Action
  (invoke [this request] "Invoke this action")
```

Actions can be created using the `action` macro:

```clojure
(ns foo
  (:require [conskit.macros :refer [action]]))

(action
  my-first-action
  [req]
  "gogogogo")
```
This is simply expands to:
```clojure
{:foo/my-first-action {:metadata {:id :foo/my-first-action}
                       :f (fn [req] "gogogogo")}}
```
How do you add more metadata?
```clojure
(action
  ^{:hello "world"}
  my-first-action
  [req]
  "gogogogo")
  
;; Expands to
{:foo/my-first-action {:metadata {:id :foo/my-first-action
                                  :hello "world"}
                       :f (fn [req] "gogogogo")}}
```

You guessed it! the macro leverages the syntax for clojure's default metadata. In Conskit terminology however, these are called **annotations**. We will see why these **annotations** are useful when looking at [Interceptors](https://github.com/conskit/conskit/wiki/Core-Concepts#interceptors) and [The Action Registry](https://github.com/conskit/conskit/wiki/Core-Concepts#the-action-registry) later.

Lastly, note that the `:id` for the action is a namespaced keyword that is created using the namespace it was defined in (`foo`) and the specified name of the action (`my-first-action`). If you don't want this default behaviour then you can always specify your own namespace on the action name:

```clojure
(action
  ^{:hello "world"}
  mynamespc/my-first-action
  [req]
  "gogogogo")
;; action id is :mynamespc/my-first-action
```

## Bindings

Bindings are not anything flashy like actions but they are very important for connecting actions to the outside world. They essentially emulate the coupling between actions and any resource (data or function) they need. Bindings are represented in a map similar to the following:

```clojure
{:important-url "http://example.com"
 :echo #(identity %)
 :send-email send-email-fn}
```

## Controllers
Controllers act as containers for actions. They will mostly be used to group the actions in a logical way but they dont add much aditional semantics. Similar to Actions, controllers are also represented by a map that gets expanded from macro `defcontroller`:

```clojure
(ns bar
  (:require [conskit.macros :refer [action]]))
  
(defcontroller my-controller
  []
  (action
    simple-action
    [req]
    (+ 1 2))
    
;; Expands to
{:name "my-controller"
 :requires []
 :metadata {}
 :ns "bar"
 :fn (fn [{:keys []}]} (merge ...))}
```

A couple of things to notice here: 
- Controllers have metadata! This means that we can annotate controllers and the actions that it contains will effectively inherit that metadata:

```clojure
(defcontroller  
  ^{:hello "world"}
  my-controller
  []
  (action
    simple-action
    [req]
    (+ 1 2))
```

- There is a `:requires` key in our map with an empty vector. Herein lies the real value of the controllers. In addition to grouping actions, controllers also act as the medium for actions to access bindings. Bindings are specified as follows:

```clojure
(defcontroller  
  ^{:hello "world"}
  my-controller
  [important-url send-email] ;; Changed here
  (action
    simple-action
    [req]
    (send-email (+ 1 2)))
    
;; Expands to
{:name "my-controller"
 :requires [:important-url :send-email]
 :metadata {:hello "world"}
 :ns "bar"
 :fn (fn [{:keys []}]} (merge ...))}
```
We will see later how this provides some guarantees around the availability of bindings at startup time
 - Finally, notice that there is no `:actions` key. This is because the actions are a part of the function (`:fn`) body and are not realized/produced until the function is called which we will see later when discussing the Action Registry
 
## Interceptors
 Interceptors, as their name might suggest, act as entry and exit gatekeepers for actions. They behave similar in nature to ring's [middleware](https://github.com/ring-clojure/ring/wiki/Concepts#middleware) or pedestal's own [intercepters](https://github.com/pedestal/pedestal/blob/master/guides/documentation/service-interceptors.md) if you're familiar. An Interceptor like its cousins Action and Controller is also a map concealed by a macro `definterceptor`:
 
```clojure
(ns baz
  (:require [conskit.macros :refer [action]]))

(definterceptor
  ^:logger
  log-things
  "I log everything"              ;; optional docstring
  [f config request]
  (log/info "Entering action")
  (let [result (f request)]
    (log/info "Leaving action")
    result))
    
;; Expands to
{:alias :logger
 :annotation :baz/logger
 :requires [] ;; Not always
 :name "log-things"
 :fn ...}
```
### How do Interceptors work
Interceptors can be declared on actions through their annotations. For example, with the above interceptor:

```clojure
(action
  ^{:logger {:level :info}}
  do-foo-things
  [request]
  "Hello World")
```
Should the alias `:logger` be already taken by another interceptor, a clash can be avoided by using the qualified version of the annotation `:baz/logger` and of course, similar to actions, you can specify your own interceptor namespace on the metadata 
```clojure
(def interceptor 
  ^:mynamespc/logger
  ...)
```

When an interceptor is called it is provided with:
- the function for the action being wrapped `(fn [request] "Hello World)`
- the configuration in annotation value `{:level :info}`
- the argument that would have originally been passed to the action `request`

Interceptors can also be declared to accept one additional parameter. You may have noticed that our interceptor map above we have a `:requires` key and it is just as your thinking, Interceptors also have access to Bindings!

```clojure
(definterceptor
  ^:logger
  log-things
  [f config #{echo important-url} request] ;; Changed here
  (log/info "Entering action")
  (let [result (echo (f request))]
    (log/info "Leaving action")
    result))
```
Note the use of a set (`#{}`) to specify the bindings.

## The Action Registry

The final piece to our big puzzle is the piece that ties everything together: **The Action Registry**.

### Services
Before we dive into what the Action Registry does outside of what it's name suggests. We need to have an understanding of what a typical TrapperKeeper project entails. Without going into too much detail (Trapperkeeper's [documentation](https://github.com/puppetlabs/trapperkeeper/blob/master/documentation/Index.md) is already comprehensive), TrapperKeeper provides a macro named [`defservice`](https://github.com/puppetlabs/trapperkeeper/blob/master/documentation/Defining-Services.md#defining-services) that defines a var with a new service with init, start and stop methods to control its lifecycle and it is referenced from a configuration file (bootstrap.cfg typically). 
```
conskit.core/registry
org.bar/another-service
```
When TrapperKeeper starts up it reads this configuration along with another (that provides settings for services). Each service listed in the file is initialized and started in a sequence dependent on the how the services depend on each other (i.e. Service A will start before Service B if Service B depends on Service A). Similarly when the service are being stopped they are done in a similar sequence.

### The ActionRegistry Service
TrapperKeeper's defservice also allows the specification of a Protocol that should be extended by your service. For Conskit a single service is defined that extends the ActionRegistry protocol:

```clojure
(defprotocol ActionRegistry
  "Functions to manage an instance of ActionRegistry"
  (register-controllers! [this controllers] [this controllers interceptors]
    "Registers a list of controllers in the form:
     [c1 c2] or [[c1 options] [c2 options]]
     where options can be {:exclude [:actionnames]} or {:include [:actionnames]}
     used to filter which actions in the controller will be registered.
     Any interceptors passed in here will be used to wrap all actions. They can be specified as:
     [in1 in2] or [[in1 options] [in2 options]]
     where options at the moment can be {:except :ignore-annotation :config :settings} which specifies 
     an annotation that can be used to exclude a particular action or controller from being wrapped 
     as well as the default config to be passed to the interceptor")
  (register-bindings! [this bindings]
    "Registers a map of bindings that will be provided to controllers at startup time.
     These bindings can then be used in actions")
  (register-interceptors! [this interceptors]
    "Registers a list of interceptors that will be used to wrap actions depending on the presence 
    of a particular annotation. The method expects a list of vars that are produced from the
    `definterceptor` macro")
  (get-action [this id]
    "Retrieve an action from the registry")
  (select-meta-keys [this key-seq] [this id key-seq]
    "Is effectively the result of mapping selectkeys on the metadata of a one or all action(s)"))
```

The maps produced by `defcontroller`, `definterceptor` and the _binding_ map are registered using `register-controllers!`, `register-interceptors!` and `register-bindings!` respectively. These methods can only be called within the `init` method of another service.

```clojure
(defservice my-service
  [[:ActionRegistry register-bindings! register-controllers! register-interceptors!]]
  (init [this context]
    (register-bindings! {:important-url "http://example.com"
                         :echo #(identity %)
                         :send-email send-email-fn})
    (register-controllers! [my-controller])
    (register-interceptors! [log-things])
    context))
```

These components are stored in a temporary container and once the `ActionRegistry` service starts it builds our map of actions through the following series of events:

1. For each registered controller, their binding requirements (`:requires`) are collected and then checked to see if they can be satisfied (i.e. if there is a binding present). An error is thrown and the build process is aborted if this is not the case.
2. For each registered controller, their functions (`:fn`) are are called with our binding map as an argument. This is essentially how the acctions eventually access to the bindings. In fact, all the actions in the map returned from that function (`:fn`) simply close over the binding it uses which helps to prevent is definition from changing at runtime.
3. The map of actions returned for a controller is now filtered using options for that contoller if provided (`{:include [...]}` or `{:exclude [...]}` as seen in the protocol definition).
4. The filtered map of actions now inherit any annotations that were placed on the controller
5. The map of actions with their newly inherited annotations are now wrapped with any interceptor that it has annotation for as well as any global interceptors if any were registered with the controllers. The binding requirements for interceptors are also checked at this point.
6. The map of intercepted/wrapped actions for each controller is then registered one by one while checking for duplicates which can be either overriden by whichever action is registered last or an error can be thrown that aborts the build process. This is predicated on the value of `allow-overides` in the registry settings/config
7. The final map of actions is store within the `ActionRegistry` service context.

That's it! At this point the actions are now all registered and can be retrieved using our `get-action` service method and invoked using `conskit.protocols/invoke` or should you just need access to the metadata `select-meta-keys` is also at your disposal.

### Interceptor Precedence/Priority

Annotations can typically be declared in any order on an action. To handle cases where certain interceptors should wrap actions in a particular order, a priority mapping can be specified in the registry settings using the fully qualified annotation name (where the higher the number, the closer it is to the action):

```
registry: {
  interceptors: {
    priorities: {
      "ck.react-server/react-server-page": 1
      "myapp.services.socket/anti-forgery": 0
    }
  }
}
```

## Conclusion
So as you can see, the proof is in the pudding. Conskit only provides 1 service with 5 methods to create and manage a map of actions which is not super impressive in and of it self but becomes a very poweful way to integrate the components of your application. What's probably more impressive is that there is no obligation to the default implementation of the `ActionRegistry` protocol provided by Conskit. In fact the beauty of TrapperKeeper and in turn this toolkit is that nothing is set in stone, everything can be replaced whether your project is still in development or has been in production for a year or two.

Go check out some of the [modules](https://github.com/conskit/conskit/wiki/Modules) available to see how conskit is used. Also, check out the official [lein template](https://github.com/conskit/ck_app) and start building something today without any worries about the coupling of your components.

Where Next? Take a look at some [Guidelines](https://github.com/conskit/conskit/wiki/Guidelines) that should make it easier to integrate your components and grow your application if you stick with them. 
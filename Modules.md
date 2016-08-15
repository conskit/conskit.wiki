| Module   | Service key |      Description | Depends On
|----------|------|-------|-------------|
| [ck.routing]() |`:CKRouter`|A generic routing module that creates a ring handler | `:Action-Registry`
| [ck.server]() |`:CKServer` |A generic web server module that can run servers using a ring handler|`:CKRouter`|
|[ck.migrations]()| `:CKMigration` | A database migrations module | None |
|[ck.mailer]()| `:CKMailer` | A email module built with [clojurewerkz/mailer](https://github.com/clojurewerkz/mailer)| None |
|[ck.react-server]()|`:CKReactServer`| A serverside rendering module for ReactJS/reagent applications built with nashorn |`:ActionRegistry`|
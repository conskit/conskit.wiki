| Module   | Service key |      Description | Depends On
|----------|------|-------|-------------|
| [ck.routing](https://github.com/conskit/ck.routing) |`:CKRouter`|A generic routing module that creates a ring handler | `:ActionRegistry`
| [ck.server](https://github.com/conskit/ck.server) |`:CKServer` |A generic web server module that can run servers using a ring handler|`:CKRouter`|
|[ck.migrations](https://github.com/conskit/ck.migrations)| `:CKMigration` | A database migrations module | None |
|[ck.mailer](https://github.com/conskit/ck.mailer)| `:CKMailer` | A email module built with [clojurewerkz/mailer](https://github.com/clojurewerkz/mailer)| None |
|[ck.react-server](https://github.com/conskit/ck.react-server)|`:CKReactServer`| A serverside rendering module for ReactJS/reagent applications built with nashorn |`:ActionRegistry`|
|[ck.config](https://github.com/conskit/ck.config)|`:EnvironmentConfigService`| Configuration module for Conskit that adds environment variable support to trapperkeeper | None |


## Building your own Module

Check out what the [ck_module](https://github.com/conskit/ck_module) template has to offer
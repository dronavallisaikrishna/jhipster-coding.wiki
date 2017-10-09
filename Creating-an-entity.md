In this application lets discuss how to create an entity in the Jhipster application.
## 1.Through Command prompt:-

We can create the entities using command prompt also in jhipster by using a command `jhipster entity`
use the following command for to know more about `jhipster entity` usage. 

                    jhipster entity --help

To create an entity we have to use `jhipster entity <entity name>` say `jhipster entity customer`.
There are multiple ways of using the `jhipster entity' as follows.

* `jhipster entity <entity name> --table-name <table_name>`- By default JHipster will generate a table name based on your entity name, if you would like to have a different table name you can do so by passing this option.
* `jhipster entity <entity name> --angular-suffix <suffix> `- If you want all your Angular routes to have a custom suffix you can pass that using this option.
* `jhipster entity <entity name> --regenerate` - This will regenerate an existing entity without asking any questions.
* `jhipster entity <entity name> --skip-server` - This will skip the server-side code and will generate only the client-side code.
* `jhipster entity <entity name> --skip-client` - This will skip the client-side code and will generate only the server-side code.
* `jhipster entity <entity name> --db` - Specify the database when skipping server side generation, has no effect otherwise.

EX:- Lets say we are creating two entities **customer** and **address** entities.
customer entity has 
1. name
2. age
3. email_id
4. Address(Many to one mapped.)

address entity has 
1. address
2. pincode


  
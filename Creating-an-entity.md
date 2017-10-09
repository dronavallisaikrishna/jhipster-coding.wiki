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
1. addr
2. pincode

Since Address is mapped many to one with Customer first create Address Entity with `jhipster entity address`
Once you start creating an entity jhipster will start asking questions.
the first question will be

**1. Do you want to add a field to your entity? (Y/n)**

If you say **y**
 the following kind of questions will be asked.

 **2. What is the name of your field?** (provide the field name)

 **3. What is the type of your field?** (Choose the type of your field)

 **4. Do you want to add validation rules to your field? (y/N)** (this is for adding the contarints like required, minlength, maxlength etc. If you respond with yes it will ask you to choose the constraints.)
 
Once you respond to the above questions it will start asking from question number 1.
After successful addition of a field to a entity Jhipster will show entity and its fields that are added till now.

**================= Address =================**\
**Fields**\
**addr (String) required **\
**pincode (Integer) required**\

Once you response with **n** to Question 1 the jhipster will take the responses for following questions to establish the relationship between the entities.  

**5. Do you want to add a relationship to another entity? (Y/n)** (Since i dont need to relate addres with anyother table iam responding with **n**).

**6. Do you want to use a Data Transfer Object (DTO)?** (choose a valid option as per your requirement).

**7. Do you want to use separate service class for your business logic?
  ❯No, the REST controller should use the repository directly
   Yes, generate a separate service class 
   Yes, generate a separate service interface and implementation
**

**Do you want pagination on your entity? (Use arrow keys)
  ❯No 
   Yes, with pagination links 
   Yes, with infinite scroll**

 **Do you want pagination on your entity**

Once you are done with responding to all above questions, if you run the application you will find entity you have created under **Entities** section.

Since we have not addedd any restriction during the `jhipster entity address` it will create both server side and client side componenents i.e forms,validators etc.



  
So as I'm new to Angular the UI solution was quite a challenge for me.

**User functionality achieved so far:**

* View list of all products and filter by:
   - Category
   - Sub category
   - Product name
* View product details
* Add product to cart from both product list and product details 
* View and edit cart
    - Update quantities
    - Remove products from cart
* Place order
    - This puts the order and its order lines into the DB
* Admin section
    - Create & update products       
    - View orders
    - View order details
* User section 
    - Users table
        - Search filter
        - Sortable
        - Paginates
* Login page to get a JWT Token from the Web API to facilitate subsequent calls to the Web API

**Angular tech learned so far**

   - Learned quite a lot of useful Angular CLI commands whilst working with the CLI in VS Code
   - Angular decorators
      - Component: Learning how they work with their Templates
      - NgModule: Understanding how external and local components are declared in a Module class and how they get used
      - Injectable: Used to create services and other class types like models to DI into components   
   - Angular directives
      - *ngFor
      - *ngIf
      - *ngModel
      - *ngForm
   - Used Angular Material to create a data table that has:
      - Filtering
      - Sorting
      - Paging
   - Use multiple module classes to handle specific concerns in the application. Such as routing, Angular Material, models and service etc. They are all get referenced in the main app.module class which makes this class so less cluttered.
   - Use inheritance in components to have generic dependencies in the parent class to keep these abstracted to make simpler child classes. Such as the UI components and also service components.  
   - Use Angular routing with routing parameters
   - Use observables and subscribe to them for the results
   - Add config service to get config from json file to prevent hard coding variable values in code
   - Calling Component events from its Template
   - 1 and 2 way property/data binding
   - Use Bootstrap, Angular Material and Font Awesome to give a consistent look and feel
   - Write service classes to perform CRUD restful service calls to the Web API using the http client
   - Implement URL guarding to only allow access to routes that is permitted, useful for the admin section of the application
   - Used ***ngFor** and ***ngForm** to write the order form details Template that enforces validation and upon completion posts the from to its Component
   - Learned enough Typescript to allow me to be able to code things such as querying data by using **filter**, **find** and **includes** Typescript methods
   - Added interceptors:
      - Error interceptor - Any http responses such as 401 are handled gracefully
      - Token interceptor - Request to the Web API need a bearer token this interceptor add the bearer token to all http requests where needed

   


        
       
     
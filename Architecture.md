![Architecture Diagram](https://github.com/bcgov/nr-forest-client/assets/7342839/fa8edd13-2c75-4601-869d-f009d9642c65)


The above diagram represents how our application interacts with all possible agents.

Here is a small summary of it:

## Forest Client

The forest client will expose a front-end application that our users can use. We currently have two types of users, **internal user** and **external user**.

All users will access the application through an exposed route from the openshift platform, that routes it to our frontend application. Both kinds of users will require authentication, and for that, we use FAM to manage authentication through a variety of methods. Once authenticated the user will be routed to its own screen where it can interact with the application.

The frontend application is built using `Vue 3` with `Typescript` and managed using `Vite`. The application is tested using `vue test utils`, `vitest` and `cypress`.

To interact with the data, the frontend application communicates through a set of REST APIs with the backend service. This backend application is built using Java 17 and Spring Boot 3 and is deployed as a native image built using GraalVM.

The frontend-facing backend has access to the new Postgres database, and in order to be able to access legacy data, it will communicate through some REST APIs with another backend service that has access to the legacy Oracle database.

The backend application also consumes data from other external APIs, such as BC Registry for Company-related information, Canada Post for address resolution, FAM for authentication and CHES (Common Hosted Email Service) for email exchange.

Once a submission is created and saved on Postgres, another process will kick in to validate some of the data against the legacy database and will move the submission to its next phase. Once done, it will ping back the backend application to notify users of the changes made to the submission

###
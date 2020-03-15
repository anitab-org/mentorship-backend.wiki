## XX/XX/XX - Topic

To do as we go

---

Below there are decisions taken during Google Summer of Code 2018

## August 2018 - Why use AWS?

AWS is being used since other previous projects were using AWS as well, such as [systers/portal](https://github.com/anitab-org/portal). Although other projects in the community use [Heroku](https://www.heroku.com/).

## July 2018 - Tasks data model implementation

Due to concerns regarding a problem of scalability with saving Tasks into the relational database as an entity, we identified the potential issue.

**Problem:** Tasks of a mentorship relation are easy to grow in number. Let's imagine at a certain time in the future we have 500 relations and each of them having 50 tasks (50 per each relation). That’s in total 500*50 tasks scattered through the Tasks table, and to get tasks from a specific current relation, a cursor will have to iterate over the whole table. This causes a scalability issue.
**Potential solution:** We agreed that we would search a solution for this besides saving as a string.

After some research about this Isabel found that SQLAlchemy allows to use JSON objects, and MySQL since version 5.7 allows this to happen:
- http://docs.sqlalchemy.org/en/latest/core/type_basics.html#sqlalchemy.types.JSON
- https://stackoverflow.com/a/15367769/6094482

Here's [Google Docs where Isabel tried to document this discussion at the time](https://docs.google.com/document/d/1Bm0SAPSKjxZNRkDsvklPdtbHxLXsHQpsPLz4m18nzC4/edit?usp=sharing) **although the thread may have more useful info.**
Here's a discussion thread I started about this issue and the solution we (me and mentors) decided to approach:
- [Initial message](https://systers-opensource.slack.com/archives/C0S15BFNX/p1532623507000096), here is the [thread](https://systers-opensource.slack.com/archives/C0S15BFNX/p1532624183000470). The initial message explains the problem and why we decided to go with JSON objects.


## May 2018 - Why use Flask framework?

The GSoC student did not have experience with backend and the mentors had experience with python. One of the mentors suggested Flask framework since it was fairly simple to pick up and quickly bootstrap a REST API application.

## May 2018 - Why use Flask-RESTPlus?

Flask-RESTPlus is the core of this backend. The REST API is built using this flask extension. The main advantage is that it supports Swagger Documentation. With this tool, we can develop the API while using annotations that help to generate the Swagger UI.

You can know more about how to use Swagger in [this Wiki page](Using-Backend-Swagger-UI).

## May 2018 - Why use Flask-JWT-Extended instead of just Flask-JWT?

[Flask-JWT-Extended](https://flask-jwt-extended.readthedocs.io/en/latest/) provides great support for [JSON Web Tokens (JWT)](https://jwt.io/) based Authentication. It provides a lot of flexibility

You can learn more here [NEEDS PAGE EXPLAINING THIS] about how User Authentication is done in this project.

Initially, we started using [Flask-JWT](https://pythonhosted.org/Flask-JWT/), but as the development progressed we started having challenges to solve that required a more flexible library. One of the issues that made us change to _Flask-jwt-extended_ was the need for extra verifications while login in a User into the system, specifically verifying if the user had the email verified. After looking into _flask-jwt_ source code and docs to see if this could be done easily the GSoC student concluded that it would require extra work by having to override some functions, as done before, and that this would overcomplicate code. Ultimately, it was agreed with the mentors to use _flask-jwt-extended_ that provided more flexibility to implement the Login API. The official documentation of _flask-jwt-extended_ shows an [example of the basic usage](http://flask-jwt-extended.readthedocs.io/en/latest/basic_usage.html) of the extension, where it shows the flexibility to verify extra fields and properties and provide custom error messages.
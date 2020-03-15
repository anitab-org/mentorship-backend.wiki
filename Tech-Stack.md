**Summary**

- **Language:** Python 3.x
- **Framework:** [Flask](http://flask.pocoo.org/)
- **Flask Extensions:** [Flask-RESTPlus](https://flask-restplus.readthedocs.io/en/stable/), [Flask-SQLAlchemy](http://flask-sqlalchemy.pocoo.org), [Flask-JWT-Extended](https://flask-jwt-extended.readthedocs.io/en/latest/), [Flask-Mail](https://pythonhosted.org/Flask-Mail)
- **Hosting Service:** Amazon Web Services (AWS), sometimes Heroku
- **Database:** Relational... Postgres

## Why use Flask framework?

The GSoC student did not have experience with backend and the mentors had experience with python. One of the mentors suggested Flask framework since it was fairly simple to pick up and quickly bootstrap a REST API application.

## Why use Flask-RESTPlus?

Flask-RESTPlus is the core of this backend, The REST API is built using this flask extension. The main advantage is that it supports Swagger Documentation.

You can know more about how to use Swagger in [this Wiki page](Using-Backend-Swagger-UI).

## Why use Flask-JWT-Extended?

[Flask-JWT-Extended](https://flask-jwt-extended.readthedocs.io/en/latest/) provides great support for [JSON Web Tokens (JWT)](https://jwt.io/) based Authentication. It provides a lot of flexibility

You can learn more here [NEEDS PAGE EXPLAINING THIS] about how User Authentication is done in this project.

Initially we started using [Flask-JWT](https://pythonhosted.org/Flask-JWT/), but as the development progressed we started having challenges to solve that required a more flexible library. One of the issues that made us change to _Flask-jwt-extended_ was the need for extra verifications while login in a User into the system, specifically verifying if the user had the email verified. After looking into _flask-jwt_ source code and docs to see if this could be done easily the GSoC student concluded that it would require extra work by having to override some functions, as done before, and that this would overcomplicate code. Ultimately, it was agreed with the mentors to use _flask-jwt-extended_ that provided more flexibility to implement the Login API. The official documentation of _flask-jwt-extended_ shows an [example of the basic usage](http://flask-jwt-extended.readthedocs.io/en/latest/basic_usage.html) of the extension, where it shows the flexibility to verify extra fields and properties and provide custom error messages.

## Why use AWS?

AWS is being used since other previous projects were using AWS as well, such as [systers/portal](https://github.com/systers/portal). Although other projects in the community use [Heroku](https://www.heroku.com/).
This page explains how the project is structured.

## Basic Architecture

<p align="center">
  <img alt="basic architecture" src="https://user-images.githubusercontent.com/11148726/44174311-ac5eaa80-a0da-11e8-92bb-ca2fe7c26f60.png">
</p>

**Main Components:**
- **Data Model:** This contains all database models, which are implemented using SQLAlchemy Model abstraction, e.g.: UserModel, Men0torshipRelationModel.
- **Data Access Object (DAO):** These classes contain functions used by the API resources and use Database Models.
- **API Resources:** This is responsible for the REST API available form the deployed server. These resources define the namespaces, i.e., resources HTTP methods. Its also responsible for Swagger documentation.


To be continued ...
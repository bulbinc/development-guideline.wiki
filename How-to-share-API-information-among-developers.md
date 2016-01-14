# Use JSON Schema 

To use JSON Schema easily, use JSON Hyper Schema and prmd

# How to use JSON make JSON Schema

## 1. Install prmd

Add prmd to Gemfile
https://github.com/interagent/prmd

and bundle install

## 2. Generate Schema model as yaml format

```zsh
$ mkdir -p schemata/yml
$ bundle exec prmd init --yaml user > schemata/yml/user.yml
```

## 3. Write Schema in yaml format

```yml:example
---
"$schema": http://json-schema.org/draft-04/hyper-schema
title: User
description: User API
stability: prototype
strictProperties: true
type:
- object
definitions:
  id:
    description: unique identifier of user
    readOnly: true
    format: uuid
    type:
    - string
  access_token:
    description: unique name of user
    readOnly: true
    type:
    - string
  access_token_expires_at:
    description: 
    readOnly: true
    type:
    - string
  identity:
    anyOf:
    - "$ref": "/schemata/user#/definitions/id"
    - "$ref": "/schemata/user#/definitions/name"
  created_at:
    description: when user was created
    format: date-time
    type:
    - string
  updated_at:
    description: when user was updated
    format: date-time
    type:
    - string
links:
- description: Create a new user.
  href: "/users/me"
  method: GET
  rel: create
  schema:
    properties: {}
    type:
    - object
  title: Create
- description: Delete an existing user.
  href: "/users/{(%2Fschemata%2Fuser%23%2Fdefinitions%2Fidentity)}"
  method: DELETE
  rel: destroy
  title: Delete
- description: Info for existing user.
  href: "/users/{(%2Fschemata%2Fuser%23%2Fdefinitions%2Fidentity)}"
  method: GET
  rel: self
  title: Info
- description: List existing users.
  href: "/users"
  method: GET
  rel: instances
  title: List
- description: Update an existing user.
  href: "/users/{(%2Fschemata%2Fuser%23%2Fdefinitions%2Fidentity)}"
  method: PATCH
  rel: update
  schema:
    properties: {}
    type:
    - object
  title: Update
properties:
  created_at:
    "$ref": "/schemata/user#/definitions/created_at"
  id:
    "$ref": "/schemata/user#/definitions/id"
  access_token:
    "$ref": "/schemata/user#/definitions/access_token"
  access_token_expires_at:
    "$ref": "/schemata/user#/definitions/access_token_expires_at"
  updated_at:
    "$ref": "/schemata/user#/definitions/updated_at"
id: schemata/user
```

## 4. Export JSON file

```zsh
$ mkdir -p schemata/json
$ bundle exec prmd combine schemata/yml/user.yml > schemata/json/user.json
```

## 5. Export doc

```
$ mkdir -p doc/api
$ bundle exec prmd doc schemata/json/user.json > doc/json_schema/user.md
```
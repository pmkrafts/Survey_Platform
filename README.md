# Survey Campaign Service (Mini Market Research Backend)

## Project Summary

A production-ready backend system that allows companies to create
surveys, collect user responses, and generate analytics insights.

Admins create survey campaigns with questions, users submit responses,
and the system processes responses asynchronously to generate aggregated
results.

This project demonstrates: - Clean backend architecture - NestJS modular
design - Async job processing with queues - Data aggregation for
analytics - Dockerized services

------------------------------------------------------------------------

# Tech Stack

## Backend

-   **Framework:** NestJS
-   **Language:** TypeScript
-   **Database:** PostgreSQL
-   **ORM:** Prisma
-   **Queue:** Redis + BullMQ
-   **Authentication:** JWT
-   **Validation:** class-validator
-   **API Docs:** Swagger

## Infrastructure

-   Docker
-   Docker Compose
-   Redis
-   PostgreSQL
-   pgAdmin

------------------------------------------------------------------------

# Core Features

## Authentication

Handles user login and registration.

Endpoints:

POST /auth/register\
POST /auth/login\
GET /auth/me

Features: - JWT authentication - role-based access

------------------------------------------------------------------------

## Survey Management

Admins create and manage surveys.

Endpoints:

POST /surveys\
GET /surveys\
GET /surveys/:id\
PUT /surveys/:id

Example Survey:

Survey: Smartphone Preference

Q1: Which phone brand do you use?\
Q2: How satisfied are you with your device?

------------------------------------------------------------------------

## Response Submission

Users submit answers to surveys.

Endpoint:

POST /responses

Example request:

{ "surveyId": 1, "answers": \[ {"questionId": 1, "value": "Samsung"},
{"questionId": 2, "value": 4} \] }

------------------------------------------------------------------------

## Analytics

Aggregates survey results for dashboards.

Endpoint:

GET /analytics/survey/:id

Example result:

Samsung: 45%\
Apple: 32%\
Others: 23%

------------------------------------------------------------------------

# System Modules

-   Auth Module
-   Survey Module
-   Response Module
-   Analytics Module
-   Queue Worker

------------------------------------------------------------------------

# Database Schema

## users

id\
email\
password\
role\
created_at

## surveys

id\
title\
description\
created_by\
status\
created_at

## questions

id\
survey_id\
text\
type

## responses

id\
survey_id\
user_id\
created_at

## answers

id\
response_id\
question_id\
value

## survey_results

survey_id\
question_id\
option\
count

------------------------------------------------------------------------

# Async Processing Flow

User submits response\
↓\
Response stored in database\
↓\
Job pushed to Redis queue\
↓\
Worker processes response\
↓\
Analytics tables updated

This ensures the API remains fast and scalable.

------------------------------------------------------------------------

# Architecture

Client (Admin / User) \| v NestJS API \|
-------------------------------- \| Auth \| Survey \| Response \|
-------------------------------- \| PostgreSQL \| Redis Queue \| Worker
\| Analytics

------------------------------------------------------------------------

## Project setup

```bash
$ npm install
```
------------------------------------------------------------------------

## Compile and run the project

```bash
# development
$ npm run start

# watch mode
$ npm run start:dev

# production mode
$ npm run start:prod
```

------------------------------------------------------------------------

## Run tests

```bash
# unit tests
$ npm run test

# e2e tests
$ npm run test:e2e

# test coverage
$ npm run test:cov
```

------------------------------------------------------------------------

## License

Nest is [MIT licensed](https://github.com/nestjs/nest/blob/master/LICENSE).

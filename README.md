# Vehicle Service Booking System

A full-stack project: users book a car or bike service and pick a time, mechanics see the
incoming requests, accept or reject them, and move each one through In Progress to Completed.

## What is in this repository

The architecture notes below and the front-end public assets.

The application source is **not** in this repository. The ASP.NET Core API and the React
application are kept in a separate private repository, so there is no code to read here.

## Stack

Backend (.NET, Clean Architecture):
- ASP.NET Core Web API
- Entity Framework Core
- Clean Architecture layout: Domain, Application, Infrastructure, Presentation
- SQL Server

Frontend:
- React with TypeScript
- Axios for API calls
- React Router for routing

## Features

For users:
- Register and log in
- Book a car or bike service
- Choose the service type and enter vehicle details

For mechanics:
- See incoming service requests
- Accept or reject a request
- Update its status: In Progress, Completed

## Project structure (Clean Architecture)

    Domain          entities and rules
    Application     use cases and interfaces
    Infrastructure  EF Core, SQL Server, external services
    Presentation    ASP.NET Core Web API

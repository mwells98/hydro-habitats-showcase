# Hydro Habitats

I built Hydro Habitats around two everyday needs of my aquarium service business. Customers need to understand what a service involves and request help. I need to take that request through scheduling, a service visit, and invoicing.

## Explore the live website

- [Hydro Habitats](https://hydrohabitats.com/) brings together services, aquarium care guides, calculators, and project examples.
- [Aquarium maintenance](https://hydrohabitats.com/maintenance.html) shows how I explain the service and present pricing on the public site.
- [Our Work](https://hydrohabitats.com/our-work/) documents aquarium projects and the work that went into them.

## Operations app walkthrough

Here is a representative workflow with a fictional customer. This walkthrough describes the production app's workflow using example details.

1. A customer requests recurring care for a freshwater aquarium through the public site.
2. An administrator reviews the request and schedules the first visit in the operations app.
3. During the visit, a technician records water test results and service notes. If interrupted, they can pause and resume the visit.
4. After completing the visit, the technician can review the visit record and the invoice workflow.

## How it is built

The site and the operations app use HTML, CSS, and JavaScript and run in separate containers. FastAPI handles application logic, PostgreSQL stores operational records, and background workers handle recurring scheduling and customer acknowledgments. Docker Compose ties the release together. Browser tests exercise the operations app against the API, and database tests check migrations and concurrent operations.

```mermaid
flowchart LR
    Site[Public website] --> API[FastAPI]
    App[Operations app] --> API
    API --> DB[PostgreSQL]
    Worker[Background workers] --> DB
```

I keep the public site in a separate container so routine site updates can use their own deployment path. Changes that touch operational data can be tested across the app, API, and database together.

This repository contains the public case study. The live website is the interactive example.

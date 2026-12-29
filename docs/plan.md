# CBB-ANALYTICS PROJECT PLAN

This doc will detail the project plan for the cbb analytics project I'll be working on over the next four weeks.
The goals of this project is to build a working, production-grade data pipeline pulling data from the Bart Torvik college basketball api, loading into a data store and building analytical models and interesting insights from that data. 
This project plan will be a living document, with frequent updates and details changing and evolving as work goes.

This work will also be used as a learning opportunity, working with AI to help me learn rather than vibe-coding a solution quickly. My goals are to learn more about ingestion libraries, technologies like iceberg and duckdb, and how to serve data effectively in a modern frontend.

## Project Plan and Milestones

- Week 1
    - Build the project plan
    - Register the Bart Torvik Rest API and CBB Data tokens
    - Create the AWS S3 account 
    - Build dlt ingestion pipelines locally, writing to duckdb
    - Wire to S3 Tables and Iceberg
    - Deploy to Render
    - Definition of done:
        - When dlt reliably ingests endpoints from Torvik and/or CBB Data and is deployed on Render writing to Iceberg
- Week 2
    - Transform data with dbt 2.0
    - Definition of done:
        - Data is transformed reliably, orchestrated, and answers the college basketball analytical questions I've attempted to answer.
- Week 3
    - Create API and Serve
    - Definition of done:
        - API is served on Render and analytical datasets are routed functionally.
- Week 4
    - UI and polish
    - Definition of done:
        - Frontend is built, reliable, performant and secure


Work will be tracked within github milestones and issues. 
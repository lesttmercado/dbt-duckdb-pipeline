# Automated Job Posting Pipeline (v1) - dbt + DuckDB

![bdt pipeline diagram](img/dbt_pipeline.png)

A public dbt + DuckDB pipeline over ~690k real job postings, rebuilt and republished automatically on every push.

- Models the raw postings into tested, documented insight marts
- Publishes the docs site and the finished warehouse - open to anyone, no credentials
- Run itself on GitHub Actions: every push and every Monday
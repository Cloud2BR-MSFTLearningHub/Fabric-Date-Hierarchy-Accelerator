# Notebook automation

Fabric notebooks are the code-first option for generating and maintaining date tables. They support reviewable logic, pipeline scheduling, and custom rules that may be awkward to express in a visual dataflow.

## PySpark path

Use [`src/notebook-date-hierarchy-pyspark.ipynb`](https://github.com/Cloud2BR-MSFTLearningHub/Fabric-Date-Hierarchy-Accelerator/blob/main/src/notebook-date-hierarchy-pyspark.ipynb) when you want to generate the table through Spark.

1. Create or upload a PySpark notebook in the Fabric workspace.
2. Attach the intended Lakehouse through the Fabric UI.
3. Review the notebook before running it: it overwrites `date_table`. Its fiscal-year formula is incorrect when the fiscal year starts in January; correct and test that case before using it.
4. Schedule it through a Data Pipeline when the date range, holidays, or derived fields need recurring maintenance.

!!! important
    This sample uses an unqualified table name, so attach the intended default Lakehouse through **Add data item** before running it. Other programmatic and fully qualified access patterns exist.

<img width="900" alt="Attach a Lakehouse to a Fabric notebook" src="https://github.com/user-attachments/assets/84172e09-3f10-44f9-a373-90ce2fa43f1d" />

## T-SQL path

Use [`src/notebook-date-hierarchy-tsql.ipynb`](https://github.com/Cloud2BR-MSFTLearningHub/Fabric-Date-Hierarchy-Accelerator/blob/main/src/notebook-date-hierarchy-tsql.ipynb) for a T-SQL-oriented workflow.

1. Use a Fabric Data Warehouse when the logic requires `CREATE TABLE` or CTAS statements.
2. The historical T-SQL notebook is not ready to run or schedule as supplied: it generates at most 1,000 dates, ignores its parameter table, appends duplicates on rerun, and drops `dbo.DateTable`. Redesign and test it in an isolated warehouse first.
3. Validate complete date coverage and uniqueness before using the resulting table.
4. Consume the table from the Power BI semantic model.

!!! tip
    Fabric Warehouse supports session-scoped [temporary tables](https://learn.microsoft.com/en-us/fabric/data-warehouse/temp-tables), subject to documented limitations.

## Operate through a pipeline

```mermaid
flowchart LR
    Git[Git-tracked notebook] --> Workspace[Fabric workspace]
    Workspace --> Pipeline[Data Pipeline schedule]
    Pipeline --> Notebook[PySpark or T-SQL notebook]
    Notebook --> Table[Conformed date table]
    Table --> Models[Power BI semantic models]
```

After making the chosen notebook safe to rerun and testing it, schedule a cadence aligned with calendar maintenance; holiday changes may need a separate controlled update.
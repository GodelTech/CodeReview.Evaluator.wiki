## Evaluation Manifest

### Overview
One of features available in **CodeReview.Evaluator** is ability to execute queries against SQLite database and persist execution results in JSON. In order to do this `evaluate` command must be used.

`evaluate` command accepts two parameters as input:
* Path to SQLite database. There are no restrictions on database which can be passed as parameter. It should be valid SQLite database.
* Path to evaluation manifest. This is `yaml` document which contains queries to execute against SQLite database.
* Path output file. Output file is `json` document containing execution results.

Data specified in SQLite database can be used to SQL query execution. Execution result is persisted in form of JSON document.

### Example

Let's assume that SQLite database contains issue statics for .NET project. Evaluation manifest is used to calculate metrics based on data stored in database. Manifest may look like this:

```yaml
queries:
  issueByCategory:
    query: SELECT * FROM Issues WHERE Category = $Category LIMIT (5)
requests:
  totalIssueCount:
    query: SELECT COUNT(*) FROM Issues
    type: Scalar
  redundanciesInCode:
    queryRef: issueByCategory
    type: Collection
    parameters:
      Category: Redundancies in Code
  topIssue:
    query: SELECT * FROM Issues LIMIT (1)
    type: Object
  issueCountByCategory:
    query: SELECT Category, COUNT(*) AS IssueCount FROM Issues GROUP BY Category
    type: Collection
  projectSize:
    query: SELECT SUM(code) FROM FileDetails WHERE Language = $Category
    parameters:
      Category: C#
    ranges:
      XS:
        end: 1000
      S:
        start: 1000
        end: 10000
      M:
        start: 10000
        end: 100000
      L:
        start: 100000
        end: 500000
      XL:
        start: 500000
```

Evaluation result may look as follows:

```json
{
  "totalIssueCount": 2266,
  "redundanciesInCode": [
    {
      "id": 3,
      "ruleId": "RedundantUsingDirective",
      "level": "Warning",
      "title": "Redundancies in Code",
      "message": "Using directive is not required by the code and can be safely removed",
      "description": "Redundant using directive",
      "category": "Redundancies in Code"
    },
    {
      "id": 5,
      "ruleId": "RedundantUsingDirective",
      "level": "Warning",
      "title": "Redundancies in Code",
      "message": "Using directive is not required by the code and can be safely removed",
      "description": "Redundant using directive",
      "category": "Redundancies in Code"
    },
    {
      "id": 7,
      "ruleId": "RedundantUsingDirective",
      "level": "Warning",
      "title": "Redundancies in Code",
      "message": "Using directive is not required by the code and can be safely removed",
      "description": "Redundant using directive",
      "category": "Redundancies in Code"
    },
    {
      "id": 9,
      "ruleId": "RedundantUsingDirective",
      "level": "Warning",
      "title": "Redundancies in Code",
      "message": "Using directive is not required by the code and can be safely removed",
      "description": "Redundant using directive",
      "category": "Redundancies in Code"
    }
  ],
  "topIssue": {
    "id": 1,
    "ruleId": "RedundantUsingDirective",
    "level": "Warning",
    "title": "Redundancies in Code",
    "message": "Using directive is not required by the code and can be safely removed",
    "description": "Redundant using directive",
    "category": "Redundancies in Code"
  },
  "issueCountByCategory": [
    {
      "category": "Common Practices and Code Improvements",
      "issueCount": 18
    },
    {
      "category": "Potential Code Quality Issues",
      "issueCount": 102
    },
    {
      "category": "Redundancies in Code",
      "issueCount": 240
    },
    {
      "category": "Redundancies in Symbol Declarations",
      "issueCount": 48
    }
  ],
  "projectSize": {
    "value": 1292,
    "range": "S"
  }
}
```
It could be seen that manifest is list of queries which are executed in the same order as they are defined in manifest. Name of each query becames a key of result in output document.

Detailed information about queries and available settings is described below.

### Queries vs Requests


### Request Types


### Request Settings
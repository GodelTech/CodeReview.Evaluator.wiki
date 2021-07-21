## Evaluation Manifest

Data specified in SQLite database can be used to SQL query execution. Execution result is persisted in form of JSON document.

Here is sample evaluation manifest:

```json

queries:
  query1:
    query: SELECT * FROM Issues WHERE RuleId = @RuleId
  query2:
    query: SELECT COUNT(*) FROM Issues WHERE Category = @Category
requests:
  inlineQuery:
    query: SELECT COUNT(*) FROM Issues WHERE Id = @IssueId
    type: Scalar
    addToOutput: true
    parameters:
      IssueId: 123
    ranges:
      red:
        end: 100
      amber:
        start: 100
        end: 200
      green:
        start: 300
  queryReference:
    queryRef: query2
    type: Object
    addToOutput: true
    parameters:
      IssueId: 123

```
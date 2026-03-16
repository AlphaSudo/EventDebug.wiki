# Replay and Reducers

EventLens can replay past events to reconstruct domain states at arbitrary points in time. This is done via reducers defined in `eventlens.yaml`.

```yaml
replay:
  default-reducer: generic     # "generic" | classpath
  reducers:
    # Example mapping an Aggregate type to a Java Reducer Class:
    # BankAccount: com.myapp.reducers.BankAccountReducer
```

## Default Reducers
- `generic`: Uses a built-in JSON-merge reducer. This will simply merge event `payload` structures sequentially.
- `classpath`: Loads custom Java reducers using the `ClasspathReducerLoader`.

As your domain model evolves, you can inject highly customized Reducers to precisely remodel complex aggregate lifecycles within the tool.

[Return Home](Home)

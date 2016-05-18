# Design

## Pipeline

All the script execution is ran through an event pipeline

1. *ScriptScanner*: scans the file system or the scan and look for scripts
2. *StoreFilter*: skips a script if it's marked as ran in script store
3. *ScriptReader*: Read the script line by line
4. *StoreUpdate*: Mark the script as started or ended in the script store
5. *VariableReplacer*: Replace `${variable}` by its value in the script
6. *MultineAggregator*: Aggregates several lines into on query|request|statement detecting start|end markers
7. *EmptyFilter*: skips empty or blank query|request|statement
8. *Executor*: execute query|request|statement on target data store
9. Display or export execute query|request|statement result


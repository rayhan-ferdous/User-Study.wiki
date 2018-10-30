## What is a module?

A module is actually nothing but a tool that performs a specific task with some inputs and provides outputs.

E.g. BubbleSort is a module that takes a list as input and outputs a sorted list.

```
[4,3,1,2] -> BubbleSort -> [1,2,3,4]
```

Another module is Add that takes two distinct numbers as inputs and outputs the sum of them.

```
111
222 -> Add -> 333
```

## What is a pipeline?

A pipeline is a chain of modules where the output data could passed as input in the next module. E.g. A dataflow with the module Double that doubles the input value.

```
111 -> Double -> 222 -> Double -> 444
```

A dataflow with extra input 1000 in the middle of the chain.

```
111
222 -> Add -> 333
              1000 -> Add -> 1333
```

## What is a Workflow?

A workflow contains one or more linear pipelines to create a Directed Acyclic Graph (DAG) that gives the whole picture of the dataflow management.
It can be compared to a flowchart in general sense. All the examples above are also simple workflows.

## What is a Workflow Management System?

A Workflow Management System is a platform where you can easily use the existing modules to create and run workflows for data analysis.
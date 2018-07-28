# Getting started
This library consists of 3 main components: workflow definition using a json DSL, implementation of task runners by extending the `TaskRunners`, and workflow events management using the provided `WorkflowEventListener` interface.

## Creating a task
Extend either the `SimpleTaskRunner` or `JoinTaskRunner` abstract class depending on the task function and implement the `runInternal(Workflow workflow, Task task)` method which performs the task. Input parameters are supplied in the `Task` class which serves as metadata. State is managed in the `Workflow` class (shared across the whole workflow).

```java
import com.jli.workflow.execution.SimpleTaskRunner;
import com.jli.workflow.metadata.Workflow;
import com.jli.workflow.metadata.Task;

public class ComputationTaskRunner extends SimpleTaskRunner {
    
    @Override
    protected void runInternal(Workflow workflow, Task task) {
        // do some calculations
    }
    
    @Override
    public String getReferenceName() {
        // optional, override for custom reference name
        // default uses class name
    }
}
```
Tasks then need to be registered by calling `TaskRegister.register` on an instance of the task runner.
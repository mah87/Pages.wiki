_*Taken from ChatGPT!_

## Background:

The orchestration pattern is a design pattern used in serverless computing to coordinate multiple functions and services into a single workflow. In Azure Functions, this pattern can be implemented using Durable Functions, a framework that provides a way to write stateful, long-running workflows using a programming model similar to Azure Functions.

### How To:
1. Install the Durable Functions extension for your Azure Functions app. Create a new Durable Function by adding a new function with the type `DurableOrchestration`.

````CS
[FunctionName("MyOrchestrator")]
public static async Task<string> RunOrchestrator(
    [OrchestrationTrigger] DurableOrchestrationContext context)
{
    // Your orchestration code here
    string result = await context.CallActivityAsync<string>("MyActivity", "input");
    return result;
}
````

`RunOrchestrator` function is a `DurableOrchestration` function that defines the workflow (this is the main orchestrators of "tasks") and calls other functions (activities) to perform specific tasks.

2. Add an activity function that performs a specific task within the workflow.

````CS
[FunctionName("MyActivity")]
public static string RunActivity([ActivityTrigger] string input)
{
    // Your activity code here
    return "Activity completed.";
}
````

`RunActivity1 function is an activity function that performs a specific task within the workflow.

3. Call the Durable Function to start the workflow.

````CS
[FunctionName("MyFunction")]
public static async Task<IActionResult> Run(
    [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post", Route = null)] HttpRequest req,
    [DurableClient] IDurableOrchestrationClient client)
{
    // Your function code here
    string instanceId = await client.StartNewAsync("MyOrchestrator", null);
    return new OkObjectResult($"Started orchestration with ID = '{instanceId}'.");
}

````
Once the workflow is started, the Durable Functions extension manages the state of the workflow and ensures that each function is called in the correct order. You can use the Durable Functions extension to monitor the status of the workflow and to handle errors that occur during the execution of the workflow.

The Orchestrator can call multiple tasks *sequentially* and can feed output from one into the other one
For example:
````CS
[FunctionName("MyOrchestrator")]
public static async Task<string> RunOrchestrator(
    [OrchestrationTrigger] DurableOrchestrationContext context)
{
    // Start activity 1
    string result1 = await context.CallActivityAsync<string>("MyActivity1", "input1");
    
    // Start activity 2
    string result2 = await context.CallActivityAsync<string>("MyActivity2", result1);
    
    // Start activity 3
    string result3 = await context.CallActivityAsync<string>("MyActivity3", result2);
    
    return result3;
}

[FunctionName("MyActivity1")]
public static string RunActivity1([ActivityTrigger] string input1)
{
    // Activity 1 code here
    return "Result 1";
}

[FunctionName("MyActivity2")]
public static string RunActivity2([ActivityTrigger] string input2)
{
    // Activity 2 code here
    return "Result 2";
}

[FunctionName("MyActivity3")]
public static string RunActivity3([ActivityTrigger] string input3)
{
    // Activity 3 code here
    return "Result 3";
}
````

NOTE: In this example all the tasks were synchronous, be sure to use async/await model in case the tasks are to be executed asynchronously.

Similarly, the orchestrator can execute tasks in parallel as seen in the example below:
````CS
[FunctionName("MyOrchestrator")]
public static async Task<string> RunOrchestrator(
    [OrchestrationTrigger] DurableOrchestrationContext context)
{
    // Start multiple activities in parallel
    var tasks = new List<Task<string>>();
    tasks.Add(context.CallActivityAsync<string>("MyActivity1", "input1"));
    tasks.Add(context.CallActivityAsync<string>("MyActivity2", "input2"));
    tasks.Add(context.CallActivityAsync<string>("MyActivity3", "input3"));
    await Task.WhenAll(tasks);

    // Combine the results from all activities
    string result1 = tasks[0].Result;
    string result2 = tasks[1].Result;
    string result3 = tasks[2].Result;
    string combinedResult = $"{result1}, {result2}, {result3}";

    return combinedResult;
}

[FunctionName("MyActivity1")]
public static string RunActivity1([ActivityTrigger] string input1)
{
    // Activity 1 code here
    return "Result 1";
}

[FunctionName("MyActivity2")]
public static string RunActivity2([ActivityTrigger] string input2)
{
    // Activity 2 code here
    return "Result 2";
}

[FunctionName("MyActivity3")]
public static string RunActivity3([ActivityTrigger] string input3)
{
    // Activity 3 code here
    return "Result 3";
}
````
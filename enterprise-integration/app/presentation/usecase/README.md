# Use cases
- [Introducing flexibility data](#introducing-flexibility-data)
- [Exploring flexibility groups](#exploring-flexibility-groups)
- [Executing switching commands](#executing-switching-commands)
- [Monitoring switching results](#monitoring-switching-results)
## Introducing flexibility data

***How do we get our existing flexibility assets into the system so that they can be managed and controlled?***

Let's start with a fresh environment. As you can see, we are currently logged in as an operator, and there is no flexibility data available.

The first step is to import the master data.

I'll navigate to the Import functionality and select the relevant files.

Before importing, the application provides a summary of the information it has identified, including the number of flexibility records found.

***Wouldn't it be useful to know how these flexibilities will be organised before we import them?***

The good thing here is that we don't need to manually organise the assets.

The master data already contains group mappings. The application automatically identifies the distinct groups and assigns the corresponding flexibilities to them.

Let's confirm the import.

As you can see, the application has now populated the available flexibility groups.

So, with a single import operation, we've introduced our flexibility assets and automatically organised them into manageable groups.

## Exploring flexibility groups

***Now that we've imported the data, how can an operator understand exactly which flexibility assets belong to a particular group?***

Let's select one of these groups.

Here, we can see the individual flexibilities associated with this group, along with their corresponding power information.

***If we have hundreds or thousands of flexibilities, would it be practical to go through every record individually?***

That's why we provide filtering capabilities.

I can apply filters to narrow down the displayed flexibilities based on the available group or category information.

This allows the operator to quickly identify the relevant assets.

***But what if I want to investigate one particular flexibility in more detail? Can I see the actual device behind it?***

Let's select one.

The application opens a detailed information panel where we can see the associated metadata, including the device to which the flexibility belongs and its corresponding relay.

***And how can I find out whether this flexibility has been switched previously?***

We simply navigate to the switching history tab.

Here, we can review its historical switching activity.

So, the application allows us to move from a high-level group overview to an individual flexibility and its underlying device information.

## Executing switching commands

***Suppose I want to switch off all the flexibilities belonging to a particular group. Would I need to select every individual flexibility and send a separate command?***

No. That's where group-level control comes into play.

Let's go back to our group overview.

I'll select the group and initiate a switching operation.

The application presents the available control options. I can choose whether I want to switch the group on or off.

Let's select the required action and press Send.

From the operator's perspective, that's all that's required to initiate the operation.

***But what happens behind the scenes, especially when we're dealing with thousands of flexibilities?***

Let's take an example where this group contains 2,500 individual flexibilities.

The application handles this internally by dividing the operation into smaller batches and distributing the requests to the connected head-end system.

The operator doesn't need to worry about how many batches are created or how the individual requests are distributed.

The application also handles asynchronous responses using correlation identifiers to associate incoming responses with the original requests.

So, what appears to the operator as one simple group-level operation is actually managed through a coordinated process in the background.

This allows us to handle large-scale flexibility control while keeping the user experience straightforward.

## Monitoring switching results

***Once I've sent a switching command, how do I know what happened? How long did it take, and how much power was controlled?***

Initiating a command is only one part of the process. We also need visibility into the outcome.

Let's navigate to the switching history.

Here, we can review the switching operations performed against different groups.

For each operation, we can see information such as the amount of power controlled and the time taken for the operation.

***And if I want to investigate the switching activity of a particular group, can I narrow down the results?***

Absolutely. We can apply filters to focus on a particular group.

This is particularly useful when an operator wants to investigate a previous operation or understand the switching activity associated with a specific group.

So, rather than simply sending commands and forgetting about them, the application provides historical visibility into the operations performed.

That brings us to the end of this use case.

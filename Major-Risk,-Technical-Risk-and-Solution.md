# Major Risk

We **don't know** how to handle with **fetch the data from API**.<br>
At first, we are not familiar with how to fetch the data from API and how to put into the Django models.

## Solution

We **study** and **exercise** with fetching the data from API.<br>
Finally, we are understand the process and can populate the data to Django model as we want.

***

# Technical Risk

Due to many trials and working with fetching data from API. We have exceed the limited of API request quota.

## (Temporary) Solution

We use the new API key when it reached the limit.

## (Suggested) Solution 

Use **Cache** of values that have queried. <br>
The **cache** should be transparent to the code, so use an Adapter or Facade.

**PS.** not yet implementing the suggested solution. 
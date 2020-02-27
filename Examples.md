## Simple use case
In this example we create a new path selector that will use some user input when available and otherwise `"C:\some\dir\"`. `UserInput` is part of the SimplePathSelector library and can be found at [`SimplePathSelector/SimplePathSelector/PathProviders/`](https://github.com/zahnom/SimplePathSelector/tree/master/SimplePathSelector/PathProviders).

```c#
// Create selector and set the order in which the path providers shall be used.
var myPathSelector =  new SimplePathSelectorBuilder()
    .FirstChoice(typeof(UserInput))
    .Otherwise(@"C:\some\dir\")
    .Create();

myPathSelector.AddPathProvider(new UserInput(inputOfUser)); // User has made some input.

string finalPath = myPathSelector; // finalPath will be inputOfUser.
```

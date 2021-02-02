
![HTML Logo](https://github.com/dwkuehne/HTML-Report-Generation-Demo/blob/master/HTML-Logo.png "HTML Logo") | HTML Report Generation Demo
-------------------------|-----------------

## The StringBuilder Class
This program uses a StringBuilder object to collect all the lines of code produced for creating an [HTML](https://github.com/dwkuehne/HTML-Report-Generation-Demo/wiki/How-HTML-is-Used) local page along with the Cascading Style Sheet for customizing the look of the [HTML](https://github.com/dwkuehne/HTML-Report-Generation-Demo/wiki/How-HTML-is-Used) page. Under one object, we can pass to functions and methods to dynamically produce the desired report for the user. The StringBuilder class has many methods available to use, but this project only uses two of them:
* .Append()
* .AppendLine()

#### Create a new StringBuilder object
```csharp
StringBuilder sb = new StringBuilder(); // Instantiate new StringBuilder object
sb.Append("Adding a string value. ");
sb.Append("This will be on the same line as the previous string.");
Console.WriteLine(sb);
```
#### Output:
`Adding a string value. This will be on the same line as the previous string.`
#### .AppendLine()
Using the .AppendLine() method will insert a new line at the end of the string. Using .AppendLine() without a string will insert a blank line.
```csharp
sb.AppendLine("The next string will be below this one.");
sb.AppendLine("Each .AppendLine() adds a line break at the end of the string.");
sb.AppendLine(); // Blank line
sb.AppendLine("Hello World!");
Console.WriteLine(sb);
```
#### Output:
```
The next string will be below this one.
Each .AppendLine() adds a line break at the end of the string.

Hello World!
```
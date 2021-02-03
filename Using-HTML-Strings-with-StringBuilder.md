![HTML Logo](https://github.com/dwkuehne/HTML-Report-Generation-Demo/blob/master/HTML-Logo.png "HTML Logo") | HTML Report Generation Demo
-------------------------|-----------------
# Combining StringBuilder and HTML
We can take what we know from the StringBuilder `.Append()` and `.AppendLine()` methods and add the HTML and CSS strings to our StringBuilder object. This example will have static information in it, but you can add dynamic data such as that from an SQL query.
#### Example Code:
```csharp
StringBuilder html = new StringBuilder();

html.AppendLine("<html>");
html.AppendLine($"<head><title>My Demo Page!</title>");

html.AppendLine("<style>");
html.AppendLine("BODY { background-color: black; }");
html.AppendLine("H1 { color: orange; }");
html.AppendLine("P { color: white; text-align: center; }");
html.AppendLine("</style>");
html.AppendLine($"</head>");

html.AppendLine("<body>");
html.AppendLine("<h1>My Large Heading!</h1>");
html.AppendLine("<p>My paragraph of text!</p>");
html.AppendLine("</body>");
html.AppendLine("</html>");
```
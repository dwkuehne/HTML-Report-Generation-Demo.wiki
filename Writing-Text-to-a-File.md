![HTML Logo](https://github.com/dwkuehne/HTML-Report-Generation-Demo/blob/master/HTML-Logo.png "HTML Logo") | HTML Report Generation Demo
-------------------------|-----------------
# Writing to a Text File
Having the HTML code in our StringBuilder object isn't enough to be displayed as a local HTML page. We need to write this information into a file with an extension of `.html` for a web browser to open. HTML files are just text files, so we can take our collection of strings we produced writing our HTML code and create a new file, write to it, then close the file. 
#### Write StringBuilder Object to File:
```csharp
// Write (and overwrite) to the hard drive using the same filename of "Report.html"
try
{
   // A "using" statement will automatically close a file after opening it.
   // It never hurts to include a file.Close() once you are done with a file.
   using (StreamWriter writer = new StreamWriter("Report.html"))
   {
      writer.WriteLine(html);
   }
   System.Diagnostics.Process.Start(@"Report.html"); //Open the report in the default web browser
}
catch (Exception)
{
   MessageBox.Show("You currently do not have write permissions for this feature.",
   "Error with System Permissions", MessageBoxButtons.OK, MessageBoxIcon.Error);
}
```
Alternatively, instead of writing to the same file and overwriting it each time, we can create a unique filename each time we run the code.
#### Unique Filename based on Date and Time:
```csharp
try
{
   // If you want a unique filename you could use a date and time with part of a name
   DateTime today = DateTime.Now;
   using (StreamWriter writer = new StreamWriter($"{today.ToString("yyyy-MM-dd-HHmmss")} - Report.html"))
   {
      writer.WriteLine(html);
   }
}
catch (Exception)
{
   MessageBox.Show("You currently do not have write permissions for this feature.",
   "Error with System Permissions", MessageBoxButtons.OK, MessageBoxIcon.Error);
}
```
### Special Considerations:
The user that runs the code must have write permissions at the location that this program executes. This is why it is important to have the `Try/Catch` code block for exception handling. Same rules will apply if you want to write the files to a special folder that holds all the `.html` files produced by this program. 
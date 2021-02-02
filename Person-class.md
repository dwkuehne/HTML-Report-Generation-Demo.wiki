![HTML Logo](https://github.com/dwkuehne/HTML-Report-Generation-Demo/blob/master/HTML-Logo.png "HTML Logo") | HTML Report Generation Demo
-------------------------|-----------------

## Person Class
This demonstration makes use of a Person class containing three properties:
1. First Name
2. Last Name
3. Age
```csharp
// Person class that has the first name, last name, and age properties.
public class Person
{
   public string strFirstName { get; set; }
   public string strLastName { get; set; }
   public int intAge { get; set; }

   public Person(string strFirst, string strLast, int intPersonAge)
   {
      strFirstName = strFirst;
      strLastName = strLast;
      intAge = intPersonAge;
   }
}
```
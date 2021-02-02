![HTML Logo](https://github.com/dwkuehne/HTML-Report-Generation-Demo/blob/master/HTML-Logo.png "HTML Logo") | HTML Report Generation Demo
-------------------------|-----------------

## HTML
Hypertext Markup Language is the standard markup language for displaying documents in a web browser. With the use of Cascading Style Sheets(CSS), the look of the HTML page can be changed to fit the design of the project. For this project, HTML is used to layout the data and CSS to stylize it. 

HTML is used to format the layout of a webpage. This will be the frame we use to place our data in. CSS is used to style the page to look a certain way. HTML can be written in any ASCII text editor (such as Notepad, Notepad++, or Brackets) and saved with a file extension of `.html`
* The `<HTML>` and `</HTML>` tags are the start and end of a webpage.
* The `<HEAD>` and `</HEAD>` tags gives information about the webpage such as the title and if there is any CSS styles being used.
* The text between the `<TITLE>` and `</TITLE>` tags are used by the browser to display the name of the page.
* `<BODY>` and `</BODY>` is where the data of the page is stored.
* `<H1>` and `</H1>` is the largest font size for headings. These can be from H1 to H6. H6 is the smallest font.
* `<P>` and `</P>` are tags to display paragraphs of text.

*Note: Tags are capitalized for readability and does not affect HTML coding at all.
#### Example:
```html
<HTML>
<HEAD><TITLE>My Demo Page!</TITLE></HEAD>
<BODY>
<H1>My Large Heading!</H1>
<P>My paragraph of text!</P>
</BODY>
</HTML>
```
#### Output:
![HTML Sample](https://github.com/dwkuehne/HTML-Report-Generation-Demo/blob/master/htmlExample.png)

## CSS
Cascading Style Sheets are used in conjunction with an HTML tags to format the way the HTML page will look. A "stylesheet" is the code that defines what each HTML tag will behave when being displayed. Each stylesheet can be unique to the HTML page or can be used to format all pages through an external stylesheet. For this project, an internal stylesheet is used to define the HTML tags.

To use CSS, you must use the `<STYLE>` and `</STYLE>` tags between the `<HEAD>` and `</HEAD>` tags.
#### CSS "Rules":
```css
BODY { background-color: black; }
H1 { color: orange; }
P {
	color: white;
	text-align: center;
  }
```
#### Modified HTML:
```html
<HTML>
<HEAD><TITLE>My Demo Page!</TITLE>
<STYLE>
BODY { background-color: black; }
H1 { color: orange; }
P {
	color: white;
	text-align: center;
  }	
</STYLE>
</HEAD>
<BODY>
<H1>My Large Heading!</H1>
<P>My paragraph of text!</P>
</BODY>
</HTML>
```
#### Output:
![CSS Example](https://github.com/dwkuehne/HTML-Report-Generation-Demo/blob/master/cssExample.png)
# EJS - Embedded JavaScript templates

For this Matching App we decided to use the template EJS because most of the people in the team have worked with EJS- Templating before. The EJS templates use a simple syntax such as `<% = EJS%>` which you implement in an html file. EJS allow you to combine data with the template and "renders" a complete HTML page where EJS takes your data and inserts it into the web page.

Features:
* Dynamic data from a database
* Repeat rendering data
* Both server JS and browser support
* Simple syntax

## Use EJS

Install
```command line 
npm install ejs
```

Require ejs in your server.js file
```javascript
let ejs = require('ejs');
```


## Source
[EJS](https://ejs.co)
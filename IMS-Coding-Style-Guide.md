## Overview
This guide defines the coding style rules for all programming languages used in this project and should be consulted to maintain code quality and structure.

# HTML
#### Document Type:
Use HTML5 as the default type for all documents. `<!DOCTYPE html>`
### General Formatting
#### Capitalization:
Use lowercase for all html code.


` <input type="submit" name="Something"> `
#### Quotation Marks:
For attribute values use double quotation marks.


`<a href="/ims/login.com" class="main_link">Home<a/>`
#### Indentation:
Indent by 4 **spaces** at a time(do not use tabs). Add child elements on a new line with indentation.

    <div>  
        <ul>  
            <li>  
            <li>  
        </ul> 
    </div> 

# PHP
#### Indentation and Spacing:
Indent by 4 **spaces** at a time(do not use tabs).
Add a space around braces for statements and loops

    while ($x > 1) {
        if (condition) {
            $foo = "boo";
        }
    }
Add a space after closing brace for functions

    public function do_something($var1, $var2) {
       return $x;
    }
#### Naming Conventions:
All variable, function and file names must be in lower case with underscore separators

    <?php
        include "file_name.php";
        
        public function my_function($num_one, $num_two) {
            return $some_num;
        }
    ?>
Class names should be in `CamelCase()`
- Documentation requirements: Appropriate links to PhpDoc doc requirements and any other information as needed

# Javascript
#### Indentation and Spacing:
Indent by 4 **spaces** at a time(do not use tabs).
Add a space around braces for statements and loops

    while (x > 1) {
        if (condition) {
            var foo = "boo";
        }
    }
Add a space after closing brace for functions

    function doSomething(x1, x2) {
       return x2;
    }
#### Naming Conventions:
All variable and function names must be lower `camelCase()`

# CSS
#### Indentation and Spacing:
Indent by 4 **spaces** at a time(do not use tabs).

    body {
        background: blue;
        width: 100%;
    }
Add a space after the last selector and before the opening brace

    #new_div .child_class {
        text-align: center;
    }
#### Naming Conventions:
Use lower case with underscore separators for all selector names

    #div_iframe {
        width: 20px;
    }

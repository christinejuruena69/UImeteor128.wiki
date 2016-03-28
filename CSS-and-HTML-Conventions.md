
* In ur CSS: Never use the bootstrap classes as a reference when adding/editing attributes. Use your own created classes/ids. Example:
Correct: 
li.student-list{..}
form#name{..}
inCorrect: 
li{}
form{}

* Indentation must be 4 spaces. 
* USE CSS/HTML/Javascript beautify for convinience. 
    1. Install it in your text editor
    2. Step 1: Go to https://packagecontrol.io/installation, select your version of sublime text then copy the code
    3. Step2:  in your editor, type ( ctrl + ~) then paste the copied code
    4. Wait for it to finish (look at the lower left side of the text editor for the message)
    5. Tap ctrl + shift + p. Type install package. Select it then enter  (look at the lower left side of the text editor    
    for the message)
    6. Kung tapos na, May lalabas na search bar.  Type Css beautify then enter. Mag iinstall na yun. Same goes for Html
    beautify and javascript beautify
* Class/ID names are all lowercase separated by dashes
* CSS names must specify the DOM element of ID or class
    a.username{ ... }
    div.image-container > img#product-name { ... }
* Template names should be PascalCase
    AccountAndClassCards
    ClassCard
    PAKI BAGO NITO ASAP!!!!
* Spaces and equal signs
    Correct: link rel="stylesheet" 
    Incorrect : <link rel = "stylesheet" 
* Always ADD enter after a curly brace
    .some-class {
        color: red;
    }
    .some-class{...}
    if { 
	...
    } 
    Else{ … }

* Space after colon only and CURLY BRACES. Use Egyptian style ;)
    CORRECT:
    .class {
        prop: value;
    }
    INCORRECT:
    .class 
    {
        prop:value;
    }
* CURLY BRACES:
    Should be like this:AKA Egyptian brackets
    .class-name {
        color: green;
    }
* Use full descriptive words to name your elements. Ofcourse you can abbreviate in times of need

**Usual issues:**
If there’s an error check the
1. Template names
2. Close your elements properly
3. Huwag manira ng CSS ng iba. or
4. If your CSS does not work, check baka may nag overwritena css sayo. PM for details or make an issue in our github page
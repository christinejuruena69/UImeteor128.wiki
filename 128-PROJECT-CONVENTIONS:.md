128 PROJECT CONVENTIONS:


1. NEVER MERGE IN THE MASTER. 
Usual git steps:
Git checkout <your branch> 
Git pull origin master
Make sure you are in your own branch while editing
git add --all/ git add .
git commit -m “<complete description of what you did/edited>”
git push <own branch>
Make a PR
 Always edit and push in your own branch then make a PR(pull request) after the modifications. Message me if you have a PR so that i can Merge it ASAP. https://yangsu.github.io/pull-request-tutorial/
Delete all comments before pushing it to your branch. If you want to keep your comment s for references, make another copy. BASTA ANG I PUPUSH SA OWN BRANCH FOR MERGING AY WALA NG COMMENT 
Never push when your code is not working. NEVER EVER. Contact me if you have a problem. CSS lang to anyway.


In ur CSS: Never use the bootstrap classes as a reference when adding/editing attributes. Use your own created classes/ids. Example:
Correct: 
li.student-list{..}
form#name{..}
inCorrect: 
li{}
form{}
Indentation must be 4 spaces. 
USE CSS/HTML/Javascript beautify for convinience. 
Install it in your text editor
Step 1: Go to https://packagecontrol.io/installation, select your version of sublime text then copy the code
Step2:  in your editor, type ( ctrl + ~) then paste the copied code
Wait for it to finish (look at the lower left side of the text editor for the message)
Tap ctrl + shift + p. Type install package. Select it then enter  (look at the lower left side of the text editor for the message)
Kung tapos na, May lalabas na search bar.  Type Css beautify then enter. Mag iinstall na yun. Same goes for Html beautify and javascript beautify
Class/ID names are all lowercase separated by dashes
CSS names must specify the DOM element of ID or class
a.username{ ... }
div.image-container > img#product-name { ... }
Template names should be PascalCase
AccountAndClassCards
ClassCard
PAKI BAGO NITO ASAP!!!!
Spaces and equal signs
Correct: link rel="stylesheet" 
Incorrect : <link rel = "stylesheet" 
Always ADD enter after a curly brace
.some-class {
    color: red;
}
.some-class{...}
if { 
	...
} 
Else{ … }

Space after colon only and CURLY BRACES. Use Egyptian style ;)
CORRECT:
.class {
    prop: value;
}
INCORRECT:
.class 
{
    prop:value;
}
CURLY BRACES:
Shoule belike this:AKA Egyptian brackets
.class-name {
    color: green;
}
Use full descriptive words to name your elements. Ofcourse you can abbreviate in times of need
NEVER MERGE IN THE MASTER. 
Usual git steps:
Git checkout <your branch> 
Git pull origin master
Make sure you are in your own branch while editing
git add --all/ git add .
git commit -m “<complete description of what you did/edited>”
git push <own branch>
Make a PR
 Always edit and push in your own branch then make a PR(pull request) after the modifications. Message me if you have a PR so that i can Merge it ASAP. https://yangsu.github.io/pull-request-tutorial/
Delete all comments before pushing it to your branch. If you want to keep your comment s for references, make another copy. BASTA ANG I PUPUSH SA OWN BRANCH FOR MERGING AY WALA NG COMMENT
If you have questions, do not hesistate to pm me

Usual issues:
If there’s an error check the
Template names
Close your elements properly
Huwag manira ng CSS ng iba. or
If your CSS does not work, check baka may nag overwritena css sayo. PM for details or make an issue in our github page

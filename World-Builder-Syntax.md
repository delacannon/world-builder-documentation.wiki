Now that World Builder has been released to the public domain, I've been flooded with questions from new users. One of the most common questions refers to the syntax of the WB programming language. The "syntax error near the insertion point" dialogue box pops up frequently when these new authors attempt to write scene code. What does it mean, and what can be done about it?

Like any spoken language, WB's programming language has its own syntax. That is a set of grammatical rules about how the code must be written. These rules include constraints on spelling, capitalization, punctuation, and the order in which the words appear in each line of code. World Builder's syntax is simple:

- Commands must be typed in capital letters -- `TEXT$`, `CLICK$`, `PLAYER@`, etc.
- Commands must be separated from the other items in statement by braces -- `{}`
- There can be no space between a command word and a brace -- `SOUND{HORN}`
- Names of scenes, characters objects and sounds must be spelled exactly the way you named them when you created them.
- Variable names must be in capital letters.

If any of the rules are broken, the syntax is wrong, and the code will not be accepted by the program. Attention to detail is important. For example, the following simple statement:

`MOVE{PLAYER@}TO{STORAGE@}`

There are numerous ways to make syntax errors in this statement. If a brace is missing, or you used a bracket instead of a brace; if the words are in lower case instead of all caps; if there's a space between one of the command words and a brace -- the statement will be unacceptable. 

When there is a syntax error in your code, the program will notify you with the familiar "syntax error" dialogue. The flashing insertion point will be on the line that contains the error, not necessarily on the error itself. So check the statement carefully, looking for anything that is not right. 

Here are some examples of correct and incorrect syntax:

`IF{TABLE.1=SCENE@}THEN` :white_check_mark:

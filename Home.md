Welcome to the LoveOnApp wiki!

#LoveOn - Stylesheet

<a name="summary1"></a>
<a name="summary2"></a>
<a name="summary3"></a>
<a name="summary4"></a>
<a name="summary5"></a>
<a name="summary6"></a>
<a name="summary7"></a>

This document is a set of code conventions to be used in the LoveOnt.

### Summary
1. [Naming Conventions](#head1)<br />
2. [Indentation](#head2)<br />
3. [File Organization](#head3)<br />
4. [Commentaries](#head7)<br />
5. [Declarations](#head13)<br />
6. [Instructions](#head18)<br />
7. [Good Practice](#head28)<br />
7. [Exceptions](#head28)<br />

<a name="head1"></a>
### 1. Naming:
###### [Summary](#summary1)

**1.1.** Use camelCase to name attributes.
```Java
// good example 
 var toDataURL = function(src, callback, outputFormat) {
...
}

```Java
// bad example
var todataurl = function(src, callback, outputFormat) {
...
}
```
**1.2.** Use camelCase to name methods and parameters.

// good example

// bad example


**1.3.** The method name should represent what it does, using a verb.

// good example

// bad example

**1.4.** Use PascalCase to name classes and interfaces.

// good example

// bad example

**1.5.** Use meaningful names to naming attributes. Abbreviations should not be used.

// good example

// bad example

**1.6.** There should be no attributes names with just one character, like a, b, c. Except the character i in loopings.

// good example

// bad example

**1.7.** Contants should be written in SCREAMING_SNAKE_CASE.

// good example

// bad example

**1.8.** Treat acronyms as words.

// good example

// bad example

<a name="head2"></a>
### 2. Formatting:

**2.1.** Use TAB to indent, with size 4.

// good example

// bad example

**2.2.** Use a blank line to separate logic groups.

// good example

// bad example

**2.3.** Lines should have less than 100 characters.

// good example

// bad example

**2.4.** The opening brace must be in the same line of the function, loops or conditional structure, and the closing brace must be in a level behind the code.

// good example

// bad example

**2.5.** There should be spaces around operators, comparators, =, : and ?.

// good example

// bad example

**2.6.** There should be no spaces after (, [ and before ), ].

// good example

// bad example

**2.7.** In loops, there should be one space after semicolons.

// good example

// bad example

<a name="head3"></a>
### 3. Comments:

**3.1.** The comments should have the same indentation as the code.

// good example

// bad example

**3.2.** The comments should start with uppercase.

// good example

// bad example

**3.3.** The comments should be written in the language used in the code.

**3.4.** It has to be used // to comments with just one line and /* … */ to comments with more than one line.

// good example

// bad example

**3.5.** It is necessary to put one blank space after the opening of a comment and after the ending of the comment in case of comments with more than one line.

// good example

// bad example

**3.6** File header
```Java
// example
/*
 * File: 
 * Purpose: 
 * Notice: 
 */
```
<a name="head4"></a>
### 4. Good Practices:

**4.1.** Numbers or strings can not be used to indicate discret values.

// good example

// bad example

**4.2.** Use constants instead of fixed numbers and strings in the code.

// good example

// bad example

**4.3.** A method must do only one task.

// good example

// bad example

<a name="head5"></a>
### 5. Exceptions:

**5.1.** Exceptions should not be ignored.

**5.2.** Generic exception should not be catched.
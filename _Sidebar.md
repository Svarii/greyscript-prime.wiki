# 📄 Methods Overview

| Category         | Method                      | Description                          |
|------------------|-----------------------------|--------------------------------------|
| **String**       | [`.color("#color")`](#color) | Apply a color to text.               |
|                  | [`.bold`](#bold)               | Make the text bold.                  |
|                  | [`.italic`](#italic)             | Make the text italic.                |
|                  | [`.underline`](#underline)       | Underline the text.                  |
|                  | [`.strike`](#strike)             | Apply strikethrough to text.         |
|                  | [`.mark`](#mark)                 | Highlight the text.                  |
|                  | [`.sub`](#sub)                   | Apply subscript to text.             |
|                  | [`.sup`](#sup)                   | Apply superscript to text.           |
|                  | [`.remove_char_last`](#remove_char_last) | Remove the last character from text. |
|                  | [`.remove_bold`](#remove_bold)    | Remove bold formatting from text.    |
|                  | [`.remove_italic`](#remove_italic) | Remove italic formatting from text.  |
|                  | [`.remove_underline`](#remove_underline) | Remove underline formatting.         |
|                  | [`.remove_strike`](#remove_strike) | Remove strikethrough formatting.     |
|                  | [`.remove_mark`](#remove_mark)    | Remove highlight from text.          |
|                  | [`.remove_sub`](#remove_sub)      | Remove subscript from text.          |
|                  | [`.remove_sup`](#remove_sup)      | Remove superscript from text.        |
|                  | [`.extract_between`](#extract_between)                   | Extract the text between the given values.           |
|                  | [`.format`](#format)                   | Allows for string interpolation.           |
| **Number**       | [`.plus(number)`](#plus)             | Add 1 or value to a number.             |
|                  | [`.minus(number)`](#minus)           | Subtract 1 or a value from a number.      |
|                  | [`.diff(number)`](#diff)             | Calculate the absolute difference.   |
|                  | [`.greater_than(number)`](#greater_than) | Check if number is greater.          |
|                  | [`.lesser_than(number)`](#lesser_than) | Check if number is lesser.           |
|                  | [`.random_from(number)`](#random_from) | Generate a random number from 0 (or number) to number.            |
| **List**         | [`.trim`](#trim)             | Removes empty list items from list ends  
|                  | [`.print`](#print)             | Loops through a list and prints each item             |
| **Function**         | [`load_lib(libName)`](#load_lib)             | load a lib from /lib opt:[ , libDir, typeExpected]             |
| **Object**       | [`SystemObject`](#SystemObject)             | Returns object type SystemObject
|                  | [`PortMemory`](#PortMemory)             | Returns object type PortMemory  
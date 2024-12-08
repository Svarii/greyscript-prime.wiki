# GreyScript Prime Home

![GreyScript](https://img.shields.io/badge/GreyScript-Prime-black?labelColor=blue&style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAC+ElEQVQ4T22T+0tTYRjHv+/u05h4KxsqW1qiiRmZEQZpCUsUJIWMJCL7IUsiCvqlftkP/gcZQr+EeClETCyk6KI/GJWSihdS58LrNnVTNy/b3M45Pe9sy6AHznue57zP+znP7WXYJ5IEGYZxBhKqSSukd3pom2GG1j6yW3ES3xmDGD7Gwoo0ilgIqKetGgnQCIIcQoBBIFelUoSCHnL20fICCjxhOVjfY5OEDgfRRqopGJCziYGjmJ82wOdVYcrhgEoTQM6JZRQVO6BWi8THe4Jc4xD2J+wG+lhLOhvpz4JXfQsZpnKotFFYcfuw43FjsKsFSewVSsqXwOSUDEMjcnGPSUM4S+Zn+qDZ9SvQ1VKK1awKMKUCVZWlcK5vobnlJQS/H9qx13h0YwRao8Bj5+lcYNIwGghQx1Nxuw6gu70E80eK4A/uwmg4DLvdAat1Diq5ErEzfbhfNopDBi+gDxXgGQeME+A4BywvxKO3swDplyqQWVKO1bUNLLs8SIiNw0BnM8bedaDGZEG6fhOIoQN6TPAUfKSqOWB2So+vPaeILIMqKhqQK0JFDOz64dveomqLqDo/i9y0UAMAHfwcQPFAw+2pYSOG+rLDzaEWivhpt0Ok6oalLH8BBdmrYTPAAeNkhVIY/ZKBiYGMiPP/AIU5DpjybHs+DJNM+kFFZKjjPxn8lAPrmCEC4OM2abMhSJGE5fQxJy4XzIOmkUtjpI18+vrf5GHRqodMIUdM4kGoo6OxZLHAvbMDh9sdAmWmbuD6xV8cwNtYvDdII3gqCezOh/YC5rLHIT45GVE6HURBgG16GhI5ebxezLpcSEncRm3ZtCSTSc/phtyNjLLgk7f1NBWafP44lmQ0UiNk/wB4IWdWVqBVbUsPKic+KqOlq+wK1iKXae5tTOy3jnP1So3uZkJqqpbxK7cvAh7FrNPl8wa8TbdLrY9THnrW9uq4T8xmsyzfs5ivS0yoppoUiYKYZrNY5JIkWMmx17mx2erq7v1qxt/r/BtM3mB6tGkzRAAAAABJRU5ErkJggg==&logoColor=white)

**GreyScript Prime** is an extension that adds a powerful set of methods and formatting shortcuts to the Grey Script language. Built to work seamlessly within **VSCode**—especially when combined with `Greybel VS`, `PHP Doc Extended`, `Plant UML`, and `JSDocs Live Preview`—it streamlines string, number, and list manipulations, as well as provides handy mechanisms for interacting with system and port objects.

---

## Contents
- [Introduction](#introduction)
- [String Methods](#string-methods)
- [Number Methods](#number-methods)
- [List Methods](#list-methods)
- [Functions Overview](#functions-overview)
- [Class Overview](#class-overview)
  - [SystemObject](#systemobject)
  - [Port Memory Object](#port-memory-object)
- [Example](#example)

---

## Introduction
GreyScript Prime is designed to optimize development efficiency. Through a set of intuitive helper methods, developers can quickly format text, manipulate numeric values, trim lists, and even integrate with system-level objects from within Grey Script code.

---

## String Methods

#### **.color**
Apply a color to the text:
    newString = "Hello"
    print(newString.color("blue")) // <color=blue>Hello</color>

#### **.bold**
    newString = "Hello"
    print(newString.bold) // <b>Hello</b>

#### **.italic**
    newString = "Hello"
    print(newString.italic) // <i>Hello</i>

#### **.underline**
    newString = "Hello"
    print(newString.underline) // <u>Hello</u>

#### **.strike**
    newString = "Hello"
    print(newString.strike) // <s>Hello</s>

#### **.mark**
    newString = "Hello"
    print(newString.mark) // <mark>Hello</mark>

#### **.sub (Subscript)**
    newString = "Hello"
    print(newString.sub) // <sub>Hello</sub>

#### **.sup (Superscript)**
    newString = "Hello"
    print(newString.sup) // <sup>Hello</sup>

#### **.remove_char_last**
    newString = "Hello"
    print(newString.remove_char_last) // Hell

#### **.remove_bold**
    newString = "<b>Hello</b>"
    print(newString.remove_bold) // Hello

Similar removal methods exist for italic, underline, strike, mark, sub, and sup.

#### **.extract_between**
    newString = "<b>0x53C737</b>"
    print(newString.extract_between("<b>", "</b>")) // 0x53C737

#### **.format** (String interpolation)
    variableString = "The quick brown %s jumps over the lazy %s"
    animalsList = ["fox", "dog"]      
    sentence = variableString.format(animalsList)
    print(sentence) // The quick brown fox jumps over the lazy dog

---

## Number Methods

#### **.plus**
    newNumber = 40
    result = newNumber.plus(2)
    print(result) // 42

#### **.minus**
    newNumber = 44
    result = newNumber.minus(2)
    print(result) // 42

#### **.diff**
    newNumber = 44
    newNumber2 = 2
    result = newNumber.diff(newNumber2)
    print(result) // 42

#### **.greater_than**
    myNumber = 42
    myNumber2 = 100
    result = myNumber.greater_than(myNumber2)
    print(result) // 0 (false)

#### **.lesser_than**
    myNumber = 42
    myNumber2 = 100
    result = myNumber.lesser_than(myNumber2)
    print(result) // 1 (true)

#### **.random_from**
(Generates a random number in a specified range)
    // Usage example would go here once defined

---

## List Methods

#### **.trim**
    myList = ["", "string", "string", "", ""]
    result = myList.trim
    print(result) // ["string", "string"]

#### **.print**
    myList = ["string1", "string2"]
    myList.print
    // Outputs:
    // string1
    // string2

---

## Functions Overview

#### **load_lib**
    lib = load_lib
    lib = load_lib("metaxploit.so")
    lib = load_lib("metaxploit.so", "/lib")
    lib = load_lib("metaxploit.so", "/lib", "MetatxploitLib")
    // typeof(lib) == "MetatxploitLib"

---

## Class Overview

### SystemObject
    terminal = get_system_object
    print typeof(terminal)           // SystemObject
    print terminal.computer.get_name // e.g. ComputerName
    print terminal.shell.launch("ls") // executes 'ls'

### Port Memory Object
    portScan = get_memory_portscan
    print typeof(portScan) // PortMemory

---

## Example
A screenshot of VSCode with Grey Script Prime and recommended plugins:
(Placeholder for image)

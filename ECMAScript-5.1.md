Saibaba Vinayakaya Namaha! Saraswati devi
-----------------------------------------

People shy away from reading specification documents. This is just a bullet pointed list of the contents of some sections of the ECMAScript 5.1 available at http://www.ecma-international.org/ecma-262/5.1/

PS: For me, on a personal note, i wanted a list, to review, now & then.Hence, this is not verbatim. It has only the key points i wanted. The key idea is it would feel easy on my eyes to read this here. That is all.

Everyone is encouraged to read the spec and gain as much insight from it as they can.

## Introduction

* This ECMA Standard is based on several originating technologies, the most well know being JavaScript(NetScape) and JScipt(Microsoft).
* The language was invented by Brendan Eich at Netscape and first appeared in that company’s Navigator 2.0 browser. 
* It has appeared in all subsequent browsers from Netscape and in all browsers from Microsoft starting with Internet Explorer 3.0.
* The development of this Standard started in November 1996. 
* The first edition of this Ecma Standard was adopted by the Ecma General Assembly of June 1997.
* That Ecma Standard was submitted to ISO/IEC JTC 1 for adoption under the fast-track procedure, and approved as international standard ISO/IEC 16262, in April 1998. 
* The Ecma General Assembly of June 1998 approved the second edition of ECMA-262 to keep it fully aligned with ISO/IEC 16262. 
* Changes between the first and the second edition are editorial in nature.
* The third edition of the Standard introduced: 
  * powerful regular expressions, 
  * better string handling, 
  * new control statements, 
  * try/catch exception handling, 
  * tighter definition of errors, 
  * formatting for numeric output 
  * and minor changes in anticipation of forthcoming internationalisation facilities and future language growth. 
* The third edition of the ECMAScript standard was adopted by the Ecma General Assembly of December 1999 and published as ISO/IEC 16262:2002 in June 2002.
* Since publication of the third edition, ECMAScript has achieved massive adoption in conjunction with the World Wide Web where it has become the programming language that is supported by essentially all web browsers. 
* Significant work was done to develop a fourth edition of ECMAScript. 
* Although that work was not completed and not published as the fourth edition of ECMAScript, it informs continuing evolution of the language. 
* The fifth edition of ECMAScript (published as ECMA-262 5th edition) codifies de facto interpretations of the language specification that have become common among browser implementations and adds support for new features that have emerged since the publication of the third edition. 
* Such features include: 
  * accessor properties, 
  * reflective creation and inspection of objects, 
  * program control of property attributes, 
  * additional array manipulation functions, 
  * support for the JSON object encoding format, and 
  * a strict mode that provides enhanced error checking and program security.
*This present edition 5.1 of the ECMAScript Standard is fully aligned with third edition of the international standard ISO/IEC 16262:2011.
* ECMAScript is a vibrant language and the evolution of the language is not complete. 
* Significant technical enhancement will continue with future editions of this specification.
* This Ecma Standard has been adopted by the General Assembly of June 2011.

## ECMAScript Language Specification

### 1 Scope

This Standard defines the ECMAScript scripting language.

### 2 Conformance

* A conforming implementation of ECMAScript must provide and support all the types, values, objects, properties, functions, and program syntax and semantics described in this specification.
* A conforming implementation of this Standard shall interpret characters in conformance with the Unicode Standard, Version 3.0 or later and ISO/IEC 10646-1 with either UCS-2 or UTF-16 as the adopted encoding form, implementation level 3. If the adopted ISO/IEC 10646-1 subset is not otherwise specified, it is presumed to be the BMP subset, collection 300. If the adopted encoding form is not otherwise specified, it presumed to be the UTF-16 encoding form.
* A conforming implementation of ECMAScript is permitted to provide additional types, values, objects, properties, and functions beyond those described in this specification. 
* In particular, a conforming implementation of ECMAScript is permitted to provide properties not described in this specification, and values for those properties, for objects that are described in this specification.
* A conforming implementation of ECMAScript is permitted to support program and regular expression syntax not described in this specification. 
* In particular, a conforming implementation of ECMAScript is permitted to support program syntax that makes use of the “future reserved words” listed in 7.6.1.2 of this specification.

### 3 Normative references

* The following referenced documents are indispensable for the application of this document. For dated references, only the edition cited applies. For undated references, the latest edition of the referenced document (including any amendments) applies.

 * ISO/IEC 9899:1996, Programming Languages – C, including amendment 1 and technical corrigenda 1 and 2

* ISO/IEC 10646-1:1993, Information Technology – Universal Multiple-Octet Coded Character Set (UCS) plus its amendments and corrigenda

### 4 Overview

* This section contains a non-normative overview of the ECMAScript language.

* ECMAScript is an object-oriented programming language for performing computations and manipulating computational objects within a host environment. 
* ECMAScript as defined here is not intended to be computationally self-sufficient; indeed, there are no provisions in this specification for input of external data or output of computed results. 
* Instead, it is expected that the computational environment of an ECMAScript program will provide not only the objects and other facilities described in this specification but also certain environment-specific host objects, whose description and behaviour are beyond the scope of this specification except to indicate that they may provide certain properties that can be accessed and certain functions that can be called from an ECMAScript program.
* A scripting language is a programming language that is used to manipulate, customise, and automate the facilities of an existing system. 
* In such systems, useful functionality is already available through a user interface, and the scripting language is a mechanism for exposing that functionality to program control. 
* In this way, the existing system is said to provide a host environment of objects and facilities, which completes the capabilities of the scripting language. 
* A scripting language is intended for use by both professional and non-professional programmers.
* ECMAScript was originally designed to be a Web scripting language, providing a mechanism to enliven Web pages in browsers and to perform server computation as part of a Web-based client-server architecture. 
* ECMAScript can provide core scripting capabilities for a variety of host environments, and therefore the core scripting language is specified in this document apart from any particular host environment.

* Some of the facilities of ECMAScript are similar to those used in other programming languages; in particular Java™, Self, and Scheme as described in:

 * Gosling, James, Bill Joy and Guy Steele. The Java™ Language Specification. Addison Wesley Publishing Co., 1996.

 * Ungar, David, and Smith, Randall B. Self: The Power of Simplicity. OOPSLA '87 Conference Proceedings, pp. 227–241, Orlando, FL, October 1987.

 * IEEE Standard for the Scheme Programming Language. IEEE Std 1178-1990.

### 4.1 Web Scripting

* A web browser provides an ECMAScript host environment for client-side computation including, for instance, objects that represent 
 * windows, 
 * menus, 
 * pop-ups, 
 * dialog boxes, 
 * text areas, 
 * anchors, 
 * frames, 
 * history, 
 * cookies, and 
 * input/output. 
* Further, the host environment provides a means to attach scripting code to events such as 
  * change of focus, 
  * page and image loading, 
  * unloading, 
  * error and abort, 
  * selection, 
  * form submission, and 
  * mouse actions. 
* Scripting code appears within the HTML and the displayed page is a combination of user interface elements and fixed and computed text and images. 
* The scripting code is reactive to user interaction and there is no need for a main program.
* A web server provides a different host environment for server-side computation including objects representing 
   * requests, 
   * clients, 
   * files; and 
   * mechanisms to lock and share data. 
* By using browser-side and server-side scripting together, it is possible to distribute computation between the client and server while providing a customised user interface for a Web-based application.
* Each Web browser and server that supports ECMAScript supplies its own host environment, completing the ECMAScript execution environment.

### 4.2 Language Overview

* The following is an informal overview of ECMAScript—not all parts of the language are described. 
* This overview is not part of the standard proper.

* ECMAScript is object-based: basic language and host facilities are provided by objects, and an ECMAScript program is a cluster of communicating objects. 
* An ECMAScript object is a collection of properties each with zero or more attributes that determine how each property can be used—for example, when the Writable attribute for a property is set to false, any attempt by executed ECMAScript code to change the value of the property fails. 
* Properties are containers that hold other objects, primitive values, or functions. 
* A primitive value is a member of one of the following built-in types: 
    * Undefined, 
    * Null, 
    * Boolean, 
    * Number, and 
    * String; 

* An object is a member of the remaining built-in type Object; and a function is a callable object. 
* A function that is associated with an object via a property is a method.
* ECMAScript defines a collection of built-in objects that round out the definition of ECMAScript entities. 
* These built-in objects include 
  * the global object, 
  * the Object object, 
  * the Function object, 
  * the Array object, 
  * the String object, 
  * the Boolean object,
  * the Number object, 
  * the Math object, 
  * the Date object, 
  * the RegExp object, 
  * the JSON object, and 
  * the Error objects 
      * Error, 
      * EvalError, 
      * RangeError, 
      * ReferenceError, 
      * SyntaxError, 
      * TypeError and 
      * URIError
* ECMAScript also defines a set of built-in operators. 
* ECMAScript operators include various 
  * unary operations, 
  * multiplicative operators, 
  * additive operators, 
  * bitwise shift operators, 
  * relational operators, 
  * equality operators, 
  * binary bitwise operators, 
  * binary logical operators, 
  * assignment operators, and 
  * the comma operator.
* ECMAScript syntax intentionally resembles Java syntax. 
* ECMAScript syntax is relaxed to enable it to serve as an easy-to-use scripting language. 
* For example, a variable is not required to have its type declared nor are types associated with properties, and defined functions are not required to have their declarations appear textually before calls to them.

### 4.2.1 Objects

* ECMAScript does not use classes such as those in C++, Smalltalk, or Java. 
* Instead objects may be created in various ways including via a literal notation or via constructors which create objects and then execute code that initialises all or part of them by assigning initial values to their properties. 
* Each constructor is a function that has a property named “prototype” that is used to implement prototype-based inheritance and shared properties. 
* Objects are created by using constructors in new expressions; for example, new Date(2009,11) creates a new Date object. 

* Invoking a constructor without using new has consequences that depend on the constructor. 
* For example, Date() produces a string representation of the current date and time rather than an object.
* Every object created by a constructor has an implicit reference (called the object’s prototype) to the value of its constructor’s “prototype” property. 
* Furthermore, a prototype may have a non-null implicit reference to its prototype, and so on; this is called the prototype chain. 
* When a reference is made to a property in an object, that reference is to the property of that name in the first object in the prototype chain that contains a property of that name. 
* In other words, first the object mentioned directly is examined for such a property; if that object contains the named property, that is the property to which the reference refers; if that object does not contain the named property, the prototype for that object is examined next; and so on.
* In a class-based object-oriented language, in general, state is carried by instances, methods are carried by classes, and inheritance is only of structure and behavior. 
* In ECMAScript, the state and methods are carried by objects, and structure, behavior, and state are all inherited.
* All objects that do not directly contain a particular property that their prototype contains share that property and its value. Figure 1 illustrates this:

* CF is a constructor (and also an object). 
* Five objects have been created by using new expressions: cf1, cf2, cf3, cf4, and cf5. 
* Each of these objects contains properties named q1 and q2. 
* The dashed lines represent the implicit prototype relationship; so, for example, cf3’s prototype is CFp. 
* The constructor, CF, has two properties itself, named P1 and P2, which are not visible to CFp, cf1, cf2, cf3, cf4, or cf5. 
* The property named CFP1 in CFp is shared by cf1, cf2, cf3, cf4, and cf5 (but not by CF), as are any properties found in CFp’s implicit prototype chain that are not named q1, q2, or CFP1. 
* Notice that there is no implicit prototype link between CF and CFp.
* Unlike class-based object languages, properties can be added to objects dynamically by assigning values to them. 
* That is, constructors are not required to name or assign values to all or any of the constructed object’s properties. 
* In the above diagram, one could add a new shared property for cf1, cf2, cf3, cf4, and cf5 by assigning a new value to the property in CFp.

### 4.2.2 The Strict Variant of ECMAScript

* The ECMAScript Language recognizes the possibility that some users of the language may wish to restrict their usage of some features available in the language. 
* They might do so in the interests of security, to avoid what they consider to be error-prone features, to get enhanced error checking, or for other reasons of their choosing. 
* In support of this possibility, ECMAScript defines a strict variant of the language. 
* The strict variant of the language excludes some specific syntactic and semantic features of the regular ECMAScript language and modifies the detailed semantics of some features. 
* The strict variant also specifies additional error conditions that must be reported by throwing error exceptions in situations that are not specified as errors by the non-strict form of the language.
* The strict variant of ECMAScript is commonly referred to as the strict mode of the language. 
* Strict mode selection and use of the strict mode syntax and semantics of ECMAScript is explicitly made at the level of individual ECMAScript code units. 
* Because strict mode is selected at the level of a syntactic code unit, strict mode only imposes restrictions that have local effect within such a code unit. 
* Strict mode does not restrict or modify any aspect of the ECMAScript semantics that must operate consistently across multiple code units. 
* A complete ECMAScript program may be composed for both strict mode and non-strict mode ECMAScript code units. 
* In this case, strict mode only applies when actually executing code that is defined within a strict mode code unit.
* In order to conform to this specification, an ECMAScript implementation must implement both the full unrestricted ECMAScript language and the strict mode variant of the ECMAScript language as defined by this specification. 
* In addition, an implementation must support the combination of unrestricted and strict mode code units into a single composite program.

4.3 Terms and definitions

For the purposes of this document, the following terms and definitions apply.

#### 4.3.1 type

set of data values as defined in Clause 8 of this specification

#### 4.3.2 primitive value

member of one of the types Undefined, Null, Boolean, Number, or String as defined in Clause 8

NOTE A primitive value is a datum that is represented directly at the lowest level of the language implementation.

#### 4.3.3 object

member of the type Object

NOTE An object is a collection of properties and has a single prototype object. The prototype may be the null value.

#### 4.3.4 constructor

function object that creates and initialises objects

NOTE The value of a constructor’s “prototype” property is a prototype object that is used to implement inheritance and shared properties.

#### 4.3.5 prototype

object that provides shared properties for other objects

NOTE When a constructor creates an object, that object implicitly references the constructor’s “prototype” property for the purpose of resolving property references. The constructor’s “prototype” property can be referenced by the program expression constructor.prototype, and properties added to an object’s prototype are shared, through inheritance, by all objects sharing the prototype. Alternatively, a new object may be created with an explicitly specified prototype by using the Object.create built-in function.

#### 4.3.6 native object

object in an ECMAScript implementation whose semantics are fully defined by this specification rather than by the host environment

NOTE Standard native objects are defined in this specification. Some native objects are built-in; others may be constructed during the course of execution of an ECMAScript program.

#### 4.3.7 built-in object

object supplied by an ECMAScript implementation, independent of the host environment, that is present at the start of the execution of an ECMAScript program

NOTE Standard built-in objects are defined in this specification, and an ECMAScript implementation may specify and define others. Every built-in object is a native object. A built-in constructor is a built-in object that is also a constructor.

#### 4.3.8 host object

object supplied by the host environment to complete the execution environment of ECMAScript

NOTE Any object that is not native is a host object.

#### 4.3.9 undefined value

primitive value used when a variable has not been assigned a value

#### 4.3.10 Undefined type

type whose sole value is the undefined value

#### 4.3.11 null value

primitive value that represents the intentional absence of any object value

#### 4.3.12 Null type

type whose sole value is the null value

#### 4.3.13 Boolean value

member of the Boolean type

NOTE There are only two Boolean values, true and false.

#### 4.3.14 Boolean type

type consisting of the primitive values true and false

#### 4.3.15 Boolean object

member of the Object type that is an instance of the standard built-in Boolean constructor

NOTE A Boolean object is created by using the Boolean constructor in a new expression, supplying a Boolean value as an argument. The resulting object has an internal property whose value is the Boolean value. A Boolean object can be coerced to a Boolean value.

#### 4.3.16 String value

primitive value that is a finite ordered sequence of zero or more 16-bit unsigned integer

NOTE A String value is a member of the String type. Each integer value in the sequence usually represents a single 16-bit unit of UTF-16 text. However, ECMAScript does not place any restrictions or requirements on the values except that they must be 16-bit unsigned integers.

#### 4.3.17 String type

set of all possible String values

#### 4.3.18 String object

member of the Object type that is an instance of the standard built-in String constructor

NOTE A String object is created by using the String constructor in a new expression, supplying a String value as an argument. The resulting object has an internal property whose value is the String value. A String object can be coerced to a String value by calling the String constructor as a function (15.5.1).

#### 4.3.19 Number value

primitive value corresponding to a double-precision 64-bit binary format IEEE 754 value

NOTE A Number value is a member of the Number type and is a direct representation of a number.

#### 4.3.20 Number type

set of all possible Number values including the special “Not-a-Number” (NaN) values, positive infinity, and negative infinity

#### 4.3.21 Number object

member of the Object type that is an instance of the standard built-in Number constructor

NOTE A Number object is created by using the Number constructor in a new expression, supplying a Number value as an argument. The resulting object has an internal property whose value is the Number value. A Number object can be coerced to a Number value by calling the Number constructor as a function (15.7.1).

#### 4.3.22 Infinity

number value that is the positive infinite Number value

#### 4.3.23 NaN

number value that is a IEEE 754 “Not-a-Number” value

#### 4.3.24 function

member of the Object type that is an instance of the standard built-in Function constructor and that may be invoked as a subroutine

NOTE In addition to its named properties, a function contains executable code and state that determine how it behaves when invoked. A function’s code may or may not be written in ECMAScript.

#### 4.3.25 built-in function

built-in object that is a function

NOTE Examples of built-in functions include parseInt and Math.exp. An implementation may provide implementation-dependent built-in functions that are not described in this specification.

#### 4.3.26 property

association between a name and a value that is a part of an object

NOTE Depending upon the form of the property the value may be represented either directly as a data value (a primitive value, an object, or a function object) or indirectly by a pair of accessor functions.

#### 4.3.27 method

function that is the value of a property

NOTE When a function is called as a method of an object, the object is passed to the function as its this value.

#### 4.3.28 built-in method

method that is a built-in function

NOTE Standard built-in methods are defined in this specification, and an ECMAScript implementation may specify and provide other additional built-in methods.

#### 4.3.29 attribute

internal value that defines some characteristic of a property

#### 4.3.30 own property

property that is directly contained by its object

#### 4.3.31 inherited property

property of an object that is not an own property but is a property (either own or inherited) of the object’s prototype
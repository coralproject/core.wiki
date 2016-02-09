# Action Primitives

Actions are carried out by someone on some( )thing(s).

The core action primitives seek to represent the underlying structures of all the things that people can do when using community software.  This abstraction layer is meant to allow plugin and app developer to create workflows without needing to think about the underlying mechanics and plumbing.  

*Note: all these probably need better names*
*Note: all schema descriptions below are intentionally vague, implementation details tbd*

## Boolean Actions

A user has either done this to that or not.  

### Examples

* Active 
	* Like, 
	* Up Vote, 
	* Subscribe
* Passive 
	* Seen, 
	* Read (aka, scrolled all the way through), 
	* clicked away from the site from

### Schema

Boolean action wraps a simple relational table model.  General implementations will probably have foreign keys for the person taking the action and the item the action is taken on.

Implementation options include creating tables for each boolean action type initialized by plugins vs having one boolean action table that indicates the boolean action type for each row.

## Value actions

An action that has a value associated with it.

Value actions may associate predefined values (such as would be shown by radio buttons or select menus) or could contain free form input.

### Examples

* Active
	* Ranking via a set of established values
	* Labeling via a set of established labels
	* Survey question answers
* Passive
	* time spent

### Schema

These wrap reference tables that either: 

* have a foreign key to a value table, or 
* contain one or more fields that the value is stored in


## Associative actions

Connecting two things together, often this includes the concept by which they are associated.  These actions generally involve the database relationships.

### Examples 

* Active
	* Adding things to lists, building collections
	* Attaching two things together under the flag of concepts like relevance, redundancy, etc...
	* Attaching things like topics to things like posts for categorizing purposes
* Passive
	* Mapping users movement between pieces of content 



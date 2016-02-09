# Coral Data Primitives


## File

A single file, aka, image, video, pdf, etc…

### Schema

* File-store *Resource* (where it located)
* Id (aka, path/filename)
* Type
	* “An image”, aka jpg, png, etc...
	* "A document", json, md, rtf, etc..
* Mime
	* extension based bindings
* Validation
	* By type
	* Size limitations
* Privacy / security policies
	* encrypt
	* hide
* Metadata
	* timestamps
	* references


## Item
A data object of any kind.  Maps to a single database record.

### Schema (draft)

* A collection of Datums
* Database Resource
	* table name
	* id - Unique (include server/product for federalizability?)
	* Fields w/ types, validation rules, and policies defined by Datums
	* Indexes
	* created_at, updated_at, deleted_at (for soft delete)
	* created_by, updated_by
* API - (aka, json representation)
	* Property names
	* Properties to expose
	* Transformations (alter data before sending out)
* Archivable 
	* Hot / Warm / Cool


### Relations
Items may be related to each other via standard 

* One-to-one (has a)
* One-to-many (has many ← → belongs to one)
* Many-to-many 
* One-to-many through (aka, a blog section may have many authors through posts)
* Polymorphic (aka, an image may belong to a user or a post or an article)


## External Reference 

*Note: This primitive may need a better name.*

A reference to something out on the internet that is not stored in the Coral system.  Aka, articles, images, videos, etc..  

Stored in the database.  Often used as reference table.  Aka: comments can be grouped by their “External Reference” to an article.

* Type
* Url
* Ownership?




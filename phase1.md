## Goals ##

The Software Laboratory project is comprised by the analysis, design and implementation of an information system to manage books, libraries, users and associated information. 
Its development is divided into 4 phases, with incremental requirements published before the beginning of each phase.

## Domain

* A _book_ author is characterized by a name.

* A _book_ is characterized at least by a ISBN identifier, title, release year, publisher and one or more authors. 
A book may also have other attributes such as its categories, and associated images. 
Books can also belong to collections (e.g. 'LS books').

* A _book instance_ is a physical copy of a book.

* A _collection_ is a set of zero or more books.

* A _library_ is an organization that owns a set of book instances and lends them to _users_.

## Management application

On the first phase, the interaction with the information system is done via commands for a console application. 
Each application execution performs one and only one command, presenting the command result on the standard output.

Each command is defined using the following generic structure

```
{method} {path} {parameters}
```

where

* the `method` defines the type of action to perform (e.g. `GET` or `POST`).
* the `path` defines the resource on which the command is executed (e.g. `/books` or `/books/123`).
* the `parameters` is a sequence of `name=value` pairs, separated by `&` (e.g. `name=LS&description=software+laboratory`). The same name can appear multiple times (e.g. author=1&author=2).

Example: `POST /collections/123 name=LS+books&bid=123&bid=456` 

## Phase 1 requirements

For phase 1, the management application must support the following commands.

### Author management

* `POST /authors` - creates a new author, given the following parameters
    * `name` - the author name.     

  This command returns the author unique identifier.

* `GET /authors` - returns a list with all authors.

* `GET /authors/{aid}` - returns the detailed information for the author identified by `aid`, including a list of authored books.

### Book management

* `POST /books` - creates a new book, given the following parameters
    * `isbn` - book ISBN identifier.
    * `title` - book name.
    * `releaseYear` - book release year.
    * `publisher`- book publisher name.
    * `author` - author identifier (can occur one or more times).
    * `category`- book category (can occur one or more times). 

  This command returns the book unique identifier.

* `GET /books` - returns a list with all books.

* `GET /books/{bid}` - returns the detailed information for the book identified by `bid`.

### Collection management

* `POST /collections` - creates a new collection, given the following parameters   
    * `name` - collection name.
    * `bid`- book identifier (can occur zero or more times)

  This command returns the collection unique identifier.

* `GET /collections` - returns a list with all collections.

* `GET /collections/{cid}/books` - returns a list with all the books in the collection identified by `cid`.

* `POST /collections/{cid}/books` - adds a book to a collections, given the following parameters
    * `bid` - book identifier.

### Tops

* `GET /tops/{n}/collections/books/count` - returns the `n` collections containing more books, sorted in decreasing order.

* `GET /tops/{n}/books/collections/count` - returns the `n` books contained in more collections, sorted in decreasing order.

* `GET /categories/{catstring}/books` - returns all the books that have the category described by `catstring`. 

## Non-functional requirements

The following non-functional requirements will be highly valued.

* Readability.
* Testability, including on machines not belonging to the development team.

## Delivery date

The project must be delivery until October 14 (end of week 5), via the creation of a 0.1.0 tag on the GitHub repository. 
## Introduction ##

This document describes the requirements for the second phase of the Software Laboratory project.

## Requirements ##

### Command request structure ###

On phase 1, the command request structure was composed by three components: method, path and parameters

~~~
{method} {path} {parameters}
~~~

For phase 2, this structure is added with a new _optional_ component, called _headers_, placed after the path and before the parameters


~~~
{method} {path} {headers} {parameters}
~~~

The headers component is composed by a sequence of name-value pairs, where each pair is separated by the '|' character. 
The name is separated from the value by the ':' character.
An example is

~~~
accept:text/plain|file-name:the-file.html
~~~

### Multiple visualisation formats ###

All the `GET` method commands must support the `accept` header, defining the format for the outputted representation:

* `text/plain`- plain text, similar to what was used in the first phase.
* `text/html` - Hypertext Markup Language (HTML).

An usage example is `GET /books accept:text/html`

If the `accept` header is absent, then the `text/html` format should be used.

The `GET` methods must also support the `file-name` header, defining the file system location for the outputted representation.
If this header is absent, then the representation is written into the standard output.

### Additional Commands ###

The developed application must support the following additional commands.

* `POST /books/{bid}/instances` - creates a new book instance. Returns the instance's unique identifier.

* `GET /books/{bid}/instances` - returns an overview of the book instances, including how many instances there are, how many are available for lease and how many are leased.

* `GET /instances/{iid}` - returns the status of the `iid` book instance, namely the book information and if it is leased or not.

* `POST /users` - creates a new library user, given the following parameters
  * `name` - the user's name.
  * `email` - the user's email.
  This command returns the user's unique identifier.

* `GET /users/{uid}` - returns the details for the user identified by `uid`, including
  * the user's name and email.
  * the books that are currently leased to that user.

* `GET /users/{uid}/leases` - returns the list of current and past leases for the user identified by `uid`.

* `GET /instances/{iid}/leases` - returns the list of current and past leases for the book instance identified by `iid`.

* `POST /instances/{iid}/checkout` - checks out (leases) the book instance identified by `iid` from the library, returning the instance return date, if the checkout can be performed, or the reason why it cannot be performed (e.g. the user has already leased too many books). The command receives the following parameters:
  * `uid` - the identifier for the user leasing the book.
  * `duration` - `short` or `long`. 
   
* `POST /instances/{iid}/checkin` - checks in (i.e. ends the lease) the book instance identified by `iid` back into the library.

* `GET /time` - returns the current system time in the following format - `2017-10-15T04:49:22+00:00`.

* `PUT /time` - defines the current system time, given the following parameters:
  * `utc` - the current time in the following format - `2017-10-15T04:49:22+00:00`. 

#### Leasing rules ####

The business rules for the library are:

* The lease period has two durations: 1 week (short) or 1 month (long).
* A user cannot lease two instances of the same book.
* A user cannot lease instances of the same book for more than 1 consecutive month. After this month period, the user must wait at least one week before leasing it again. 
* Any user can simultaneously have at most 3 short leases and 2 long leases.
* Any instance returned after the due date introduces a penalty equal to double the number of days that exceeded that date.
  * A user cannot lease an instance while having another instance with an expired lease.
  * Penalties due to different instances do add up.
  * After returning the last instance, an user is not allowed to lease any instance for `d` days, where `d` is the user's penalty number. 

### Interactive operation ###

If the application is called with empty arguments, then it should enter into an _interactive mode_.
In this mode, the application repeatedly reads a line from the standard input and executes the corresponding command. 
This repetition is stopped by the execution of a command with `EXIT` method.

## Delivery date ##

The phase 2 must be delivered until 4 November (end of week 8), via the creation of a 0.2.0 tag on the GitHub repository.
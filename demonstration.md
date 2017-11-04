* Each group will have 12 minutes for the showcase.
* It is strongly recommended the creation of a script with all the commands to execute.
* Each group should use a laptop with VGA or mini display port.

## Steps ##
1. Clone the group repo to a new folder.

1. Checkout the phase 2 tag (`0.2.*` tag).

1. Use gradle to clean and build the project.

1. Use gradle to clean and build the project again.

1. Run `GET /time` command directly from the console (not from inside the application nor from the IDE). Ensure the application ends after showing the current time.

1. Run `PUT /time 2017-11-01T00:00:00+00:00` command directly from the console.

1. Wait at least one second and run `GET /time` directly from the console.

1. List books directly from the console. Ensure the application ends after showing an empty list.

1. Start the application without any parameters and execute the following commands from inside the application.

1. Create user `Alice` with email `alice@example.com`.

1. Create user `Bruno` with email `bruno@example.com`.

1. Create the author `Donald Knuth`.

1. Create the author `Gerald Sussman`.

1. Create the author `Harold Abelson`.

1. Create the author `Graham Hutton`.

1. Create the book "The TeXbook" with ISBN `978-0201134483`, release in 1984, published by `Addison-Wesley`, 
authored by `D. Knuth`, with the categories `Electronic Documents` and `Desktop Publishing`. Add 1 instance.

1. Create the book "Surreal Numbers" with ISBN `978-0201038125`, released in 1974, published by `Addison-Wesley`, authored by `D. Knuth`, with the categories `Mathematics`. Add 3 instances.

1. Create the book "Structure and Interpretation of Computer Programs" with ISBN `978-0262510875`, released in 1996, published by `MIT Press`, authored by `G. Sussman` and `H. Abelson`, with the categories `Software Development` and `Programming Languages`. Add 2 instances.

1. Create the book "Programming in Scheme" with ISBN `978-0894261152`, released in 1988, published by `Scientific Press`, authored by `H. Abelson`, with the categories `Programming Languages`. Add 1 instance.

1. Create the book "Programming in Haskell" with ISBN `978-1316626221`, released in 2016, published by `Cambridge University Press`, authored by `G. Hutton`, with the categories `Mathematics`. Add 1 instance.

1. List all authors.

1. Create the collection "Scheme" with the book "Programming in Scheme".

1. Create the collection "Books by H. Abelson" with the books "Programming in Scheme" and "Structure and Interpretation of Computer Programs".

1. Run `GET /tops/3/collections/books/count`

1. Checkout books "The TeXbook" and "Programming in Scheme" by user `Alice` for one month.

1. Checkout book "Programming in Haskell" by user `Alice` for one month. Ensure the checkout is not allowed.

1. Show leases by user `Alice`.

1. Show leases by user `Bruno`

1. Run `PUT /time 2017-12-02T00:00:00+00:00`

1. Checkout book "Programming in Haskell" by user `Alice` for one week. Ensure the checkout is not allowed.

1. Checkin books "The TeXbook" and "Programming in Scheme" by user `Alice`.

1. Checkout book "Programming in Haskell" by user `Alice` for one week. Ensure the checkout is not allowed.

1. Run `PUT /time 2017-12-03T00:00:00+00:00`.

1. Checkout book "Programming in Haskell" by user `Alice` for one week. Ensure the checkout is not allowed.

1. Run `PUT /time 2017-12-10T00:00:00+00:00`.

1. Checkout book "Programming in Haskell" by user `Alice` for one week.

1. Show leases by user `Alice`.

1. Exit the application.

 
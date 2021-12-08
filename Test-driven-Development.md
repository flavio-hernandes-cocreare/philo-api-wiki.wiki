This project was developed based on tests that are written before the production code!

**Table of Contents**

- [About TDD](#about-tdd)
- [Testing Documentation](#testing-documentation)
- [Running the tests](#running-the-tests)
  - [Running a specific test](#running-a-specific-test)

---

## About TDD

Basically, Test-driven development (TDD) is based on small cycles of unit tests, one for each functionality of the system.

For each feature of the system a test is created before the feature itself. This new test created will initially fails until we implemented the funcionality itself as best as possible to make the test pass! That simple!

## Testing Documentation

- [PHPUnit](https://phpunit.de/documentation.html)
- [Laravel Testing](https://laravel.com/docs/8.x/testing#introduction)

## Running the tests

Using `artisan test` *(recommended)*

```console
philo api art test
```

Using `phpunit` *(alternative and original way)*
```console
philo api test
```

> This command will generate the coverage report in the `./report` folder.

### Running a specific test

To run an specific test you need to use the `--filter=` parameter, the accepted value are:

- a full class name
- a full method name
- a piece of class or method name

Exemple:

```console
philo api test --filter=YourSpecificUnitTest
```

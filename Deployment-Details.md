[project-domino-latest] follows the master branch.
A build may be promoted from [project-domino-latest] to [project-domino-testing], and from there to [project-domino].

[project-domino-latest] uses an SQLite3 database stored locally, which is destroyed with every commit to the master branch.
[project-domino-testing] and [project-domino] use the same PostgreSQL database. Because of this, it is extremely important to ensure that [project-domino-testing] is always "safe," both in terms of application security and protection against accidental database damage.

[project-domino-latest]: https://project-domino-latest.herokuapp.com/
[project-domino-testing]: https://project-domino-testing.herokuapp.com/
[project-domino]: https://project-domino.herokuapp.com/
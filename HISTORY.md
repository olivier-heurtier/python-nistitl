
Release History
===============

0.7
---

- Change of licence and copyright
- PR#1: Raise NistException on empty and unterminated buffers in Message.parse (thanks to sainakakkar2006)
- Add support of Python 3.15 - drop Python 3.10

0.6 (2025-10-26)
----------------

- Add support for Python up to 3.14
- Provide additional aliases for type 15 records

0.5 (2022-01-14)
----------------

- Add Python 3.10
- Support multi-line value in ASCII fields
- Add more samples in the doc (for type-4 records)
- Upgrade pip, switch to PEP517 packaging
- Fix pylint issues
- Fix doc
- Add additional aliases for type-15 records
- Add __len__ method on Field and SubField classes

0.4 (2020-11-19)
----------------

- Improve error reporting when record length is not correct


0.3 (2020-10-29)
----------------

- Add Python 3.9
- Rework exception management to introduce an error code and remove one exception class
- Add option to sort tags by numeric order


0.2 (2020-03-22)
----------------

- Drop Python 3.5, add Python 3.8
- Add a full example in the documentation

0.1 (2019-05-29)
----------------

- Initial release


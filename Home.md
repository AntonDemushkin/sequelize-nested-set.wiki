Welcome to the sequelize-nested-set docs!

**Sequelize Nested Set** - a library to store and manage [nested set](https://en.wikipedia.org/wiki/Nested_set_model) trees using [Sequelize](https://github.com/sequelize/sequelize) version 4 or 5. It supports multi-root trees.

I'm trying to keep all functions good-documented, but still I'm working on the docs to provide you more info about the functions and examples.

P.S. Don't forget star this library. It stimulates me to support the library! ⭐️

P.P.S. If you feel like you could help me with the library (writing docs, adding new features, testing, fixing bugs or anything else) - you are welcome! Just email me at fremail@ya.ru if you need any info or have a question.

# Methods (API)

I separated the methods into 5 categories to keep it simple. If you just want to get a full list of functions - welcome to [All Methods](https://github.com/fremail/sequelize-nested-set/wiki/All-Methods-(API)) page.

Categories of the methods:
- [Creating a record](https://github.com/fremail/sequelize-nested-set/wiki/Creating-a-record) - when you want to **create a new record** e.g. _create root_ or _insert as first child_
- [Getting records](https://github.com/fremail/sequelize-nested-set/wiki/Getting-records) - when you want to get some records from DB; e.g. _get root_ or _get children_
- [Moving a record](https://github.com/fremail/sequelize-nested-set/wiki/Moving-a-record) - when you want to **move an existing record**; e.g. _move to another parent_
- [Checking a record](https://github.com/fremail/sequelize-nested-set/wiki/Checking-a-record) - when you want to check a record; e.g. _does it have children?_
- [Destroy a record](https://github.com/fremail/sequelize-nested-set/wiki/Destroy-a-record) - when you want to delete the record or prepare it to move; e.g. _delete_ or _detach_
=======
Database tables management tips
=======

.. sectionauthor:: Louis Chmn <louis@chmn.me>

When creating a new table for your application you might want to read the following tips to not make mistakes.

1. Add an auto-incremented `id` column. This will ease the use of `QBMapper` + `Entity` approach:
    - https://github.com/nextcloud/server/blob/master/lib/public/AppFramework/Db/QBMapper.php
    - https://github.com/nextcloud/server/blob/master/lib/public/AppFramework/Db/Entity.php

.. code-block:: php
    $table->addColumn('id', Types::BIGINT, [
        'autoincrement' => true,
        'notnull' => true,
        'length' => 20,
        'unsigned' => true,
    ]);

2. Set a primary key to prevent errors in clustered setups. You can use the `id` field for that.

.. code-block:: php
    $table->setPrimaryKey(['id']);

3. Don't use table name longer than 23 characters. As Oracle is limited to 30 chars and we need 3 more for `oc_` at the beginning and 5 for the primary key suffix `_pkey`.

4. It is useful to manually set the name of indexes to manipulate them if needed in the future. Note that the names of the index are "global" database wide in some DBs. So having generic names can create conflicts.

.. code-block:: php
    $table->addUniqueIndex(['your', 'column', 'names', '...'], 'table_name_uniq_feature');

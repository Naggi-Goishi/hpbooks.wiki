1. Make a migration file under db/migrate
2. Require `../db_table` by relative path
3. Define a Variable, `table_name` in staring and `columns` in hash
4. Call `DB_Table.new(table_name, columns)`

Example
```ruby
require_relative '../db_table'

table_name = 'users'
colums = {
  password: :string,
  email: :string,
  first_name: :string,
  middle_name: :string,
  last_name: :string
}

DB_Table.new(table_name, colums);
```
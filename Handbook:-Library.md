To access the rush objects from within any Ruby program:
```ruby
require path_to_rush_repo_checkout + 'rush/lib/rush'
```

The shell starts you in a local context. To use the library, you need to create this context first:
```ruby
local = Rush::Box.new('localhost')
local['/Users/adam/new_file.txt'].create.write "Hello, world"
```

[[Previous: Bash|Handbook:-Bash]] - [[Next: Environment|Handbook:-Environment]]


source: https://web.archive.org/web/http://rush.heroku.com/handbook/library

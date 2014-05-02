Set permissions on a file or dir:
```ruby
file.access = { :user_can => :read_and_write, :group_and_other_can => :read }
```

Check existing permissions:
```ruby
puts "I can't read it" unless file.access[:user_can_read]
```

[[Previous: File Contents|Handbook:-File-Contents]] - [[Next: Processes|Handbook:-Processes]]

source: https://web.archive.org/web/http://rush.heroku.com/handbook/access

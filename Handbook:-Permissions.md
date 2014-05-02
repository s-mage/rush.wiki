Set permissions on a file or dir:
```
file.access = { :user_can => :read_and_write, :group_and_other_can => :read }
```

Check existing permissions:
```
puts "I can't read it" unless file.access[:user_can_read]
```


source: https://web.archive.org/web/http://rush.heroku.com/handbook/access
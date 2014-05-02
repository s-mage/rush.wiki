You can customize your rush shell environment by putting Ruby commands into ~/.rush/env.rb. For example, you might assign some variable to common directories or hosts that you use:
```ruby
myproj  = home['projects/myproj/']
another = home['projects/another/'] 
gems    = root['/usr/lib/ruby/gems/1.8/gems/']

www     = Rush::Box.new('www.mydomain.com')  
db      = Rush::Box.new('db.mydomain.com')
```

You can also mix commands in to the dir and file array classes by putting methods into ~/.rush/commands.rb, like so:
```ruby
def most_recent_modification 

  entries.map { |e| e.last_modified }.max

end
```

[[Previous: Library|Handbook:-Library]] - [[Next: Remote|Handbook:-Remote]]


source: https://web.archive.org/web/http://rush.heroku.com/handbook/environment

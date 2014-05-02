Directories can use standard globbing to produce an array of files:
```ruby
dir['*.jpg']
```
You can then operate on those groups of files:
```ruby
dir['*.jpg'].each { |f| f.rename f.name.gsub(/thumb-/, 'thumbnail_') }
```

Use doubleglob to do a recursive find:
```ruby
dir['**/*.rb'] # -> all ruby files in the project
```

The result is an array that can be operated on however you like:
```ruby
(dir['**/*.rb'] + dir['**/*.erb']).select { |f| f.size > 10.kb }
```

[[Previous: Shell|Handbook:-Shell]] - [[Next: File Contents|Handbook:-File-Contents]]

source: https://web.archive.org/web/http://rush.heroku.com/handbook/globbing

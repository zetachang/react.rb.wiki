Some special rules apply when strings are rendered.  By default when any render method or tag block returns a string the string is wrapped in a `span` tag.

For example

```ruby
def render
  "my fat string"
end
```

Will generate <span>My fat string</span>  and

```ruby
def render
  div { "in a div" }
end
```

will generate <div><span>in a div</span></div>

You can 


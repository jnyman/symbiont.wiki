Consider the following test script:

```ruby
require 'symbiont'

class Practice
  attach Symbiont
 
  url_is 'http://localhost:9292/practice'
 
  article :practice, id: 'practice'
  text_field :name,  -> { practice.text_field(id: 'name') }
  text_field :email, -> { practice.text_field(id: 'email') }
end

Symbiont.set_browser
 
page = Practice.new
page.view
```

Notice how the `:name` and `:email` elements are declared. Normally you would probably do this:

```ruby
  text_field :name, id: 'name'
  text_field :email, id 'email'
```

However, sometimes you may want to make sure to only consider elements that are inside another element. You can use a proc/lambda/block to locate an element, which is what you see in the example above.

The block is executed in the context of the page, so that other accessors can be used. Consider the `:practice` element above. It refers to an `article` element. The `:name` and `:email` are then declared in the context of that element. These can still be operated upon in your script in the normal way:

```ruby
page.name.set 'Testing'
page.email.set 'me@me.com'
```

This ability does allow you to provide a generalized element declaration. For example, consider this revised page definition:

```ruby
class Practice
  attach Symbiont
 
  url_is 'http://localhost:9292/practice'
 
  article :practice, id: 'practice'
 
  text_field :form_value do |value|
    practice.text_field(id: value)
  end
end
```

With the above in place, I could write calls to populate the form elements like this:

```ruby
page.form_value('name').set 'Testing'
page.form_value('email').set 'me@me.com'
```

Notice there that I never declared the `:name` or `:email` elements in my page model.

Instead I declared a generalized `text_field` called `:form_value` which will populate the elements as long as the appropriate name was passed in for them. In this case, the "appropriate name" meant that the name had to match the id attribute.

You are not limited to that implementation, however. Consider this modification to the page definition:

```ruby
class Practice
  attach Symbiont
 
  url_is 'http://localhost:9292/practice'
 
  article :practice, id: 'practice'
 
  a :page_link do |text|
    practice.a(text: text)
  end
end
```

With that in place, I could click a link by doing this:

```ruby
page.page_link('View Weight Calculator in Frame').click
```

Here notice that I'm looking for the text of the link as opposed to an id.

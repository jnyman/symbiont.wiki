Frames and iFrames are essentially just a context that nests elements, which means the working with [[nested elements|Nested Elements]] information is useful in this context as well.

Consider the following test script:

```ruby
require 'symbiont'

class Practice
  attach Symbiont
 
  url_is 'http://localhost:9292/practice'
  
  link :view_in_frame, text: 'View Weight Calculator in Frame'
	
  iframe :boxframe, class: 'fancybox-iframe'
  text_field :weight, -> { boxframe.text_field(id: 'wt') }
end

Symbiont.set_browser

page = Practice.new
page.view
page.view_in_frame.click
```

Here an `iframe` element is declared. A particular text field is declared as existing within the context of the iframe. This means you can query and manipulate the text field as you normally would.

Your test logic might look like this, for example:

```ruby
page.weight.set '200'
```

This makes sure that the `weight` text field, which is inside the iFrame as opposed to on the current page, will be used.
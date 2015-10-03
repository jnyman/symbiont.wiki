Start off with the following:

```ruby
require 'symbiont'

class Practice
  attach Symbiont
  
  url_is 'http://localhost:9292/practice'

  select_list :sith_list, id: 'sith'
  iframe :iframe1, id: 'iframe_1'
end

Symbiont.set_browser

@page = Practice.new(@browser)
@page.view
```

One interesting way to scroll a page is to call the `@browser` instance and simply send the spacebar command to it, which causes the browser to scroll.

```ruby
2.times do
  @browser.send_keys :space
end
```

This would hit the space key two times on the current browser instance. You can do this with an element as well. In the above practice page, the iframe elements are small enough that they have a scroll bar. You can do this:

```ruby
@page.iframe1.send_keys :space
```

You can also use the scroll API. You can scroll to named locations as follows:

```ruby
@browser.scroll.to :center
@browser.scroll.to :bottom
@browser.scroll.to :top
```

You can also scroll to particular (x,y) coordinates:

```ruby
@browser.scroll.to [0, 500]
```

Finally, you can scroll to a particular element on the page, as such:

```ruby
@browser.scroll.to @page.sith_list
```
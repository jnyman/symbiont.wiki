Symbiont can help you with "drag and drop" functionality. This consists in getting element references to the item you want to drag and the location you want to drag it to.

Here is an example script showing the technique.

```ruby
#!/usr/bin/env ruby

require 'symbiont'

require 'rspec/expectations'
include RSpec::Matchers

class Practice
  attach Symbiont
  
  url_is 'http://localhost:9292/practice'
  
  div :draggable, id: "draggable"
  div :droppable, id: "droppable"
end

Symbiont.set_browser

@page = Practice.new
@page.view

expect(@page.droppable.text).to eq "Drop here"

@page.draggable.fire_event("onmousedown")
Symbiont.browser.driver.action.click_and_hold(@page.draggable.wd).perform
Symbiont.browser.driver.action.move_to(@page.droppable.wd).perform
@page.droppable.fire_event("onmouseup")

expect(@page.droppable.text).to eq "Dropped!"
```

The key thing to note here is that you have to make calls to the @page and the @browser driver. Specifically, on the page you have to fire the "onmousedown" and "onmouseup" events. The former handles holding the mouse down on a given object prior to dragging and the latter handles releasing the mouse button after the element has been dragged.

The actual dragging action has to be delegated down to the driver.
Sometimes you will be dealing with actions on the browser that cause events to happen solely in context of the browser page. This means there will be no page load and no existing elements will necessarily change state. However, what will happen in those cases is that the DOM itself will change. Symbiont does provide a mechanism to handle that. Specifically, it relies on the waitr-dom-wait gem, which Symbiont includes as a dependency.

I'll describe and demonstrate this via some RSpec scripts. First start with the following:

```ruby
require 'symbiont'
require 'rspec'
require 'rspec/collection_matchers'

class Practice
  attach Symbiont

  url_is 'http://localhost:9292/practice'

  button :long,  id: 'long'
  button :quick, id: 'quick'
  button :stale, id: 'stale'
  button :fade,  id: 'fade'

  div :dom_events,    id: 'container1'
  div :stale_event,   id: 'container2'
  div :effect_events, id: 'container3'
end
```

These buttons will cause actions that change the DOM by adding material to the div elements. To test that out, try the following:

```ruby
context 'when the dom is changed' do
  before(:each) do
    symbiont_browser
    @page = Practice.new
    @page.view
  end

  it 'will wait using an observer' do
    expect(@page.dom_events.wait_until_dom_changed).to eq(nil)
    expect(@page.dom_events.when_dom_changed).to have(0).spans
    
    @page.quick.click
    
    @page.dom_events.wait_until_dom_changed
    expect(@page.dom_events.when_dom_changed).to have(20).spans
  end
end
```

Here you can see that the `wait_until_dom_changed` and `when_dom_changed` methods are called on the `dom_events` object. Clicking the button causes twenty span elements to be generated in the `dom_events` div. The trick here is that `when_dom_changed` waits for the DOM to actually be changed before doing anything. To test that you, could remove the call to `.when_dom_changed` and see that the above test fails.

You can specify how long you want to wait for the DOM to change based on a timeout. For example, the above test will generate twenty spans but it will take longer than a second to do so. So you could replace line 14 above with:

```ruby
@page.dom_events.wait_until_dom_changed(timeout: 1)
```

You would find that fails.

The key difference above is that `wait_until_dom_changed` provides very simple DOM waiting: it simply waits for a given interval of time for the DOM to change. The `when_dom_changed` is designed to be called on a specific element that may return other elements. In the example above, the DOM ended up with a div that contained a series of spans.

Let's say, however, that when clicking the button, instead of spans appearing, a link appears. And when that link appears you want to click it. In that case, you could do something like this:

```ruby
@page.dom_events.when_dom_changed.a(text: 'Click Me').click
```

What this basically says is that "when the DOM changes such that the 'dom_events' div contains a link that has the text 'Click Me', then click that link."

You can also use blocks. For example, I could do something like this to check the spans:

```ruby
  it 'will wait using an observer' do
    @page.quick.click
    @page.dom_events.when_dom_changed do |div|
      expect(div.spans.size).to eq 20
      expect(div).to have(20).spans
    end
  end
```

If you wanted to do the link-clicking example with a block, you could do this:

```ruby
@page.dom_events.when_dom_changed do |div|
  div.a(text: 'Click Me').click
end
```

You can use timeouts, intervals and delays as part of the DOM wait checking. Here are some examples:

```ruby
  it 'will wait using a custom interval' do
    @page.long.click
    expect(@page.dom_events.when_dom_changed(:interval => 1.1)).to have(5).spans
  end

  it 'will raise a timeout error' do
    @page.quick.click
    expect { @page.dom_events.when_dom_changed(:timeout => 2).spans }.to raise_error(Watir::Wait::TimeoutError)
  end

  context 'when run more than one time' do
    it 'will wait for the DOM consecutively' do
      3.times do |i|
        @page.quick.click
        expect(@page.dom_events.when_dom_changed(:timeout => 5, :delay => 2)).to have(20 * (i + 1)).spans
      end
    end
  end
```

The timeout is fairly simple: you just specify a value in seconds. The interval refers to how long to wait before checking that the DOM has been modified. So with the first test above, the test will wait 1.1 seconds before actually for the DOM change. The delay refers to how long to wait before the DOM should start being updated.  So with the third test above you can see that the DOM changes are being made to happen three times. The DOM checking will be held off for two seconds but will not wait longer than a total of five seconds for the changes to occur.

Going back to the example of clicking the link and using each of the above, you could have the following:

```ruby
@page.dom_events.when_dom_changed(timeout: 10).a(text: 'Click Me').click
@page.dom_events.when_dom_changed(interval: 2).a(text: 'Click Me').click
@page.dom_events.when_dom_changed(delay: 5).a(text: 'Click Me').click
```

The default values for timeout, interval, and delay are 30, 0.5, and 1, respectively. If you want to specify values for the timeout, delay and interval, you can do this:

```ruby
Watir::Dom::Wait.timeout = 8
Watir::Dom::Wait.interval = 0.2
Watir::Dom::Wait.delay = 2
```

Do note that DOM waiting techniques like those shown above can be used in any context in which the DOM changes, including popular browser effects. Here's a specific example:

```ruby

  it 'will properly handle fading' do
    @page.fade.click
    text = @page.effect_events.when_dom_changed.span.text
    expect(text).to eq('Faded')
  end
```

The above handles the browser "fade" effect.

When using Symbiont you will be traversing the DOM tree at all times in order to find elements. The element declarations within page definitions allow you to bring some order to that but it may not be obvious how to utilize the DOM when you can only consider elements relative to other elements.

Start with this test script:

```ruby
require 'symbiont'

class Stardate
  attach Symbiont

  url_is 'http://localhost:9292/stardate'

  ul :facts, id: 'fact-list'
end

Symbiont.set_browser

@page = Stardate.new
@page.view
```

With that, you can get the text of the entire unordered list by doing this:

```ruby
result = @page.facts.text
```

That simply gets a giant string of all the text from the ul element. That's not necessarily very helpful but it shows an easy way to get it. You can refine that approach.

## Find Element Based on Ancestors

You can locate an element based on ancestors. Any element that contains the target element is considered an "ancestor". Ancestor elements can be used to reduce the scope of where Symbiont searches for an element. The element type method will only look for the element within the html of the calling object. There's a couple of things to note:

* When the calling object is the browser, the entire page will be searched.
* When the calling object is an element, only the html of that element will be searched.

With the above page definition, I could refine the script a bit to look like this:

```ruby
result = @page.facts.li.text
expect(result).to match 'episode "The Neutral Zone"'
```

Here I chain element type methods that identify the unique ancestors. So with this, Symbiont is only looking for a `ul` element with id "fact-list" anywhere within the browser. Then, only within the `ul` element found, Symbiont will look for the first `li` element. If using the browser directly, this would be equivalent to:

```ruby
@browser.ul(id: 'fact-list').li.text
```

Another thing you can do with this is traverse the element that is declared (the `ul`) for multiple sub-elements (in this case, `li`) and then pull specific information from internal elements:

```ruby
@page.facts.lis.find do |item|
  item.links.find do |link|
    puts link.attribute_value('name')
  end
end
```

Here I look for all links that are contained with the list items of the declared `ul` element. For any link found, I pull out the name attribute.

## Find Element Based on Descendants

There are several approaches that can be used to locate an element based on its descendants, which are the elements within the target element. Let's say the `li` elements did not have any distinguishing attributes. However, they do have child link elements with unique attributes. One approach is to iterate through the `li` elements until one is found with specified link.

This is a case where you need to call to the browser, not the page. So let's consider this slightly modified page definition:

```ruby
class Stardate
  attach Symbiont

  url_is 'http://localhost:9292/stardate'

  lis :fact_items, xpath: '//*[@id="fact-list"]/li'
end
```

There I've declared an element that will be multiple list items (`lis`) called `:fact_items`. I'm finding that by an xpath that checks for "fact-list" (which is the id of the `ul`) and then looks for descendant elements (`li`). Thus I can do this in my script:

```ruby
result = @page.fact_items.find do |link|
  link.a(href: /Neutral_Zone/)
end

expect(result.text).to match 'episode "The Neutral Zone"'
```

Calling down to the browser (rather than the page) would actually make this simpler and not require an element declaration at all:

```ruby
result = @browser.lis.find do |link|
  link.a(href: /Neutral_Zone/)
end

expect(result.text).to match 'episode "The Neutral Zone"'
```

There are some alternatives to this. One is you could use a call to the browser (rather than the page) along with the Ruby map action:

```ruby
@browser.lis(xpath: '//*[@id="fact-list"]/li').map(&:text)
```

Or, since the `:fact_items` element is declared:

```ruby
@page.fact_items.map(&:text)
```

If the html structure is stable, you can locate the descendant link (using standard locators) and then traverse the DOM up to the parent (in this case, the `li` element). Consider the following page definition:

```ruby
class Stardate
  attach Symbiont

  url_is 'http://localhost:9292/stardate'

  spans :fact_items, class: 'site-item'
end
```

This relies on the fact that on the Stardate page, each list item starts with a span element that has a class of 'site-item'. So if that's all I knew, I could get the list text by checking the parent of the span item, which would be an `li` element, like this:

```ruby
@page.fact_items.each do |item|
  puts item.parent.text
end
```

Note that with this you could reuse a bit of logic from before:

```ruby
puts @page.fact_items.map(&:text)
```

That would get you just the text of the fact items span element (rather than the li element).
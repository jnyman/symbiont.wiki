This page will document external aspects of the Symbiont API. This refers to methods that Symbiont makes available to you that are part of the underlying browser driver. Symbiont proxies itself to watir-webdriver and, by extension, selenium-webdriver. What this does is allow the API of those drivers to be exposed via Symbiont.

The external API is mainly concerned with getting at aspects of an element so that you can query or manipulate that element on the web page. This page will focus on a small subset of the external API, which details querying elements for their states or attributes. Any manipulation of elements presented here will be generic (i.e., works with most elements in the same way) rather than specific (works in relation to the abilities of a given element).

This page will be presented in the form of snippets of an executable script. The script will run against one of the Dialogic pages.

* [Common Attributes](#Common-Attributes)
* [Attributes and Styles](#Attributes-and-Styles)
* [Focus, Flash, and Fire](#Focus-Flash-and-Fire)
* [Key Press Simulation](#Key-Press-Simulation)

Your test script should start like this:

```ruby
require 'symbiont'
require 'rspec'
include RSpec::Matchers
 
class Practice
  attach Symbiont
 
  url_is 'http://localhost:9292/practice'
  url_matches /:\d{4}/
  title_is 'Dialogic - Practice Page'
 
  radio      :multiphasic,      id:  'mtc'
  button     :confirm,          id:  'confirmButton'
  text_field :name,             id:  'name'
  textarea   :conspiracy,       id:  'conspiracy'
  label      :camo_armor_label, for: 'camoArmor'
end

Symbiont.set_browser
 
page = Practice.new
```

<a name="Common-Attributes"></a>
## Common Attributes

You can query the common attributes that are generally provided for in the HTML specifications.

For example, you can grab the individual markup of an element:

```ruby
expect(page.multiphasic.html.include? 'name="vaporize" value="mtc"').to be_truthy
```

You can grab the id of an element:

```ruby
expect(page.multiphasic.id).to eq 'mtc'
```

You can grab the value of an element:

```ruby
expect(page.multiphasic.value).to eq 'mtc'
```

You can grab the class name:

```ruby
expect(page.multiphasic.class_name).to eq 'required'
```

You can grab the tag name:

```ruby
expect(page.multiphasic.tag_name).to eq 'input'
```

<a name="Attributes-and-Styles"></a>
## Attributes and Styles

You can get style information related to an element.

```ruby
expect(page.camo_armor_label.style('color')).to eq 'rgba(227, 198, 133, 1)'
expect(page.camo_armor_label.style('text-shadow')).to eq 'rgba(0, 0, 0, 0.75) 1px 1px 1px'
```

You can get also attribute information by calling the specific attribute that you want to query.

```ruby
expect(page.signup_form.attribute_value('method')).to eq 'post'
expect(page.signup_form.attribute_value('action')).to eq 'http://localhost:9292/practice#'
```

<a name="Focus-Flash-and-Fire"></a>
## Focus, Flash, and Fire

You can "fire" events by calling the event attribute method provided on the element:

```ruby
expect(page.confirm.fire_event('on_click')).to be_truthy
```

You can flash an element to give a visual indication of what element is being queried or manipulated:

```ruby
page.name.flash
```

You can set the focus on an element and then check to determine if that focus has been set correctly. This can also be helpful to check if a given element is given focus by default when a page appears in the browser.

```ruby
page.conspiracy.focus
expect(page.conspiracy.focused?).to be_truthy
```

<a name="Key-Press-Simulation"></a>
## Key Press Simulation

You can use send key presses to an element and that includes using modifier characters, like Alt, Shift, or Ctrl.

```ruby
page.name.send_keys 'Testing'
page.name.send_keys [:control, 'a'], :space
page.name.send_keys 'Testing', :arrow_left, ' Symbiont'
page.name.send_keys [:control, 'a'], :space
```

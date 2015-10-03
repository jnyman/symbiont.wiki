This page will document external aspects of the Symbiont API. This refers to methods that Symbiont makes available to you that are part of the underlying browser driver. Symbiont proxies itself to watir-webdriver and, by extension, selenium-webdriver. What this does is allow the API of those drivers to be exposed via Symbiont.

The external API is mainly concerned with getting at aspects of an element so that you can query or manipulate that element on the web page. This page will focus on the subset of the external API which details what you can do to manipulate various DOM elements to exercise them as part of a test script.

This page will be presented in the form of snippets of an executable script. The script will run against one of the Dialogic pages.

* [Checkboxes](#checkboxes)
* [Radios](#radios)
* [Images](#images)
* [Text Fields, Text Areas](#text)
* [Select Lists](#select-lists)
* [Frames, iFrames](#frames)
* [Custom Elements](#custom-elements)

Your test script should start like this:

```ruby
require 'symbiont'

require 'rspec'
include RSpec::Matchers
 
class Practice
  attach Symbiont
 
  url_is 'http://localhost:9292/practice'
  url_matches /:\d{4}/
  title_is 'Symbiote - Practice Page'
 
  checkbox    :enable_sith_list, id:       'toggleSith'
  radio       :multiphasic,      id:       'mtc'
  text_field  :name,             id:       'name'
  textarea    :conspiracy,       id:       'conspiracy'
  select_list :sith_power,       id:       'sith'
  select_list :concepts,         id:       'physics'
  link        :view_in_frame,    id:       'framed_page'
  element     :clicker,          tag_name: 'crypto', id: 'doubleClickNS'
  iframe      :boxframe,         class:    'fancybox-iframe'
  text_field  :weight,           -> { boxframe.text_field(id: 'wt') }
end
 
Symbiont.set_browser
 
page = Practice.new
page.view
```

<a name="checkboxes"></a>
## Checkboxes

You can check or uncheck a checkbox element. An alias for check is set and an alias for uncheck is clear. You can also call checked? or set? actions to determine the current state of a checkbox.

```ruby 
page.enable_sith_list.check
expect(page.enable_sith_list.checked?).to be_truthy

page.enable_sith_list.uncheck
expect@page.enable_sith_list.checked?).to be_falsy

page.enable_sith_list.set
expect(page.enable_sith_list.set?).to be_truthy

page.enable_sith_list.clear
expect(page.enable_sith_list.set?).to be_falsy
```

<a name="radios"></a>
## Radios

You can set a radio element. Once set, you cannot "unset" it. (There is no clear for a radio like there is for a checkbox.) You can also call a set? action to determine the current state of a radio.

```ruby
page.multiphasic.set
expect(page.multiphasic.set?).to be_truthy
```

<a name="images"></a>
## Images

You can check if images are loaded as well as get specific information about the image.

```ruby
expect(page.logo.loaded?).to be_truthy
expect(page.logo.height).to eq 276
expect(page.logo.width).to eq 270
expect(page.logo.alt).to eq 'Practice Image'
expect(page.logo.src).to eq 'http://localhost:9292/img/practice.png'
```

Do note that you can also click on images simply by passing the click event to the element.

```ruby
page.logo.click
```

This will have no effect, of course, unless the image is set as a linkable object.

<a name="text"></a>
## Text Fields, Text Areas

Text fields and text areas work largely the same in that you can set a value in them or you can read the value of them. The value, in the case of either field, corresponds to the text that is present in the field.

```ruby
page.name.set 'Tester'
expect(page.name.value).to eq 'Tester'

page.conspiracy.set 'Illuminati'
expect(page.conspiracy.value).to eq 'Illuminati'
```

<a name="select-lists"></a>
##Select Lists

You can select an option from a select list and then check that the selected item is, in fact, the one showing up in the list as selected. You can also check the value of the option. Select lists, keep in mind, have the visible option text and a corresponding markup attribute called value. Those are not necessary going to be the same.

(Note: the "enable sith list" check box is set below first because the select list is initially disabled.)

```ruby
page.enable_sith_list.set
page.sith_power.select 'Sundering Assault'
expect(page.sith_power.selected? 'Sundering Assault').to be_truthy
expect(page.sith_power.value).to eq 'sundering assault'
```

You can select an item by value rather than by option:

```ruby
page.sith_power.select_value('vicious slash')
expect(page.sith_power.selected? 'Vicious Slash').to be_truthy
```

You can check if a select list includes a particular option:

```ruby
expect(page.sith_power.include? 'Withering Decapitation').to be_truthy
```

Beyond using selected? as above, you can get all of the selected options, although this mainly only is a concern if you are dealing with a select list that allows multiple selection:

```ruby
page.sith_power.select 'Sundering Assault'
result = page.sith_power.selected_options.map { |e| e.text }.compact
expect(result).to eq ["Sundering Assault"]
```

You could do something similar to the above but getting the selected values rather than selected options:

```ruby
result = page.sith_power.selected_options.map { |e| e.value }.compact
expect(result).to eq ["sundering assault"]
```

You can get the entire contents of a select list as an array.

```ruby
result = page.sith_power.options.each do |item|
  item.text
end
expect(result).to be_an Array
expect(result[0].text).to eq '--Please Select One--'
expect(result[1].text).to eq 'Force Lightning'
expect(result[2].text).to eq 'Sundering Assault'
expect(result[3].text).to eq 'Vicious Slash'
expect(result[4].text).to eq 'Withering Decapitation'
```

You can select multiple options if the list supports it:

```ruby
page.concepts.options.each do |option|
  option.select if option.text == 'Tachyonic Antitravel'
  option.select if option.text == 'Krasnikov Tubes'
end
result = page.concepts.selected_options.map { |e| e.text }.compact
expect(result).to be_an Array
expect(result[0]).to eq 'Tachyonic Antitravel'
expect(result[1]).to eq 'Krasnikov Tubes'
```

You can clear a select list if that select list allows you to select multiple options:

```ruby
page.concepts.clear
result = page.concepts.selected_options.map { |e| e.text }.compact
expect(result).to be_empty
```

<a name="frames"></a>
## Frames, iFrames

You have to declare elements that are in a frame or iframe as within a context, which you can see in the page definition provided above. There is an element called :boxframe and there is a text field (:weight) that is indicated as being inside the context of :boxframe. Once you do that, however, you can simply manipulate the objects just as you normally would:

```ruby
page.view_in_frame.click
page.weight.when_present.set '200'
```

Here the link is clicked that opens up the iframe. Then the weight field, which exists in the iframed page, is set to a value of 200. Note that the "when_present" qualifier is used to allow for the fact that the iframe may take some time to render.

<a name="custom-elements"></a>
## Custom Elements

Some applications use element types that are not in the specifications. The crypto element type is not defined in the html specifications. As a result, Symbiont does not (and cannot) define a crypto method as part of an element declaration. To locate these elements, you can use the generic element method with a tag_name locator, which is what you see in the above page definition. Once you've done that, you can manipulate that element just as you would any other.

```ruby
page.clicker.double_click
```
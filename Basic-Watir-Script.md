The script here shows you how you would interact with a page using the watir-webdriver library without Symbiont or the use of the page object pattern. The rspec library is being used here but that's a choice rather than a requirement.

```ruby
#!/usr/bin/env ruby

require 'watir-webdriver'

require 'rspec/expectations'
include RSpec::Matchers

@browser = Watir::Browser.new :firefox

@browser.goto 'http://localhost:9292/stardate'

expect(@browser.title).to eq 'Symbiote - Stardate Calculator'
expect(@browser.url).to eq 'http://localhost:9292/stardate'

@browser.checkbox(id: 'enableForm').set
@browser.radio(id: 'tngEra').set

@browser.text_field(id: 'stardateValue').set '56844.9'
@browser.button(id: 'convert').click

date = @browser.text_field(id: 'calendarValue').value

expect(date).to match '2379'
expect(date).to eq 'Mon, 05 Nov 2379 09:19:26 GMT'

@browser.close
```

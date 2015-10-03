This version is very similar to [[Basic Symbiont Script]] but it relegates the actions to the page definition. This way not just the elements but the actions on those elements are encapsulated within a distinct object.


```ruby
#!/usr/bin/env ruby

require 'symbiont'

require 'rspec/expectations'
include RSpec::Matchers

class Stardate
  attach Symbiont
  
  url_is      'http://localhost:9292/stardate'
  url_matches /:\d{4}\/stardate/
  title_is    'Dialogic - Stardate Calculator'

  checkbox   :enable,        id: 'enableForm'
  radio      :tng_era,       id: 'tngEra'
  text_field :stardate,      id: 'stardateValue'
  text_field :calendar,      id: 'calendarValue'
  button     :convert,       id: 'convert'
	
  def convert_tng_date(value)
    enable.check
    tng_era.set
    stardate.set value
    convert.click
  end
  
  def date_should_contain(value)
    expect(calendar.value).to match value
  end

  def date_should_be(value)
    expect(calendar.value).to eq value
  end
end

Symbiont.set_browser

@page = Stardate.new
@page.view

expect(@page.verified?).to be_truthy

@page.convert_tng_date('56844.9')
@page.date_should_contain('2379')
@page.date_should_be('Mon, 05 Nov 2379 09:19:26 GMT')

@browser.close
```
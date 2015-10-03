Below is an example of a very basic script using Symbiont. You should compare this with the [[Basic Watir Script]]. The main difference you can see between the two scripts is the use of a page object.

```ruby
#!/usr/bin/env ruby

require 'symbiont'

require 'rspec/expectations'
include RSpec::Matchers

class Stardate
  attach Symbiont
  
  url_is      'http://localhost:9292/stardate'
  url_matches /:\d{4}\/stardate/
  title_is    'Symbiote - Stardate Calculator'

  checkbox   :enable,        id: 'enableForm'
  radio      :tng_era,       id: 'tngEra'
  text_field :stardate,      id: 'stardateValue'
  text_field :calendar,      id: 'calendarValue'
  button     :convert,       id: 'convert'
end

Symbiont.set_browser

@page = Stardate.new
@page.view

expect(@page).to be_verified

@page.enable.check
@page.tng_era.set
@page.stardate = '56844.9'
@page.convert.click

date = @page.calendar.value

expect(date).to match '2379'
expect(date).to eq 'Mon, 05 Nov 2379 09:19:26 GMT'

Symbiont.browser.close
```
It can be very handy to create helper methods for using select lists. For example, start with this script:

```ruby
require 'symbiont'
require 'colorize'

require 'rspec'
include RSpec::Matchers

class Practice
  attach Symbiont

  url_is 'http://localhost:9292/practice'

  select_list :villain_list, id: 'villain'
  select_list :physics_list, id: 'physics'

  def select_villain(villain)
    begin
      villain_list.select(villain)
    rescue Watir::Exception::NoValueFoundException
      puts 'ERROR: Missing Select List Option'.red
      puts "You tried selecting '#{villain}' from the villain list."
    end
  end

  def verify_villain_is(villain)
    result = get_selected_option_for(villain_list)
    expect(result).to eq villain
  end

  def select_random_villain
    list = villain_list.options.map(&:text)
    list.shift
    item = list[rand(list.length)]
    villain_list.select(item)
  end

  def select_physics_options(*list)
    physics_list.options.each do |option|
      option.select if list.include? option.text
    end
  end

  def get_selected_option_for(object)
    option = object.selected_options.map(&:text).compact
  end

  alias_method :get_selected_options_for, :get_selected_option_for
end

Symbiont.set_browser

page = Practice.new
page.view
```

The basic way for me to select an item from a select list is simply to call the Watir `select` method on the element declared for that list.

```ruby
page.villain_list.select 'Carnage'
```

However I could also use my convenience method:

```ruby
page.select_villain('Carnage')
page.select_villain('Deadlock')
```

This method has the benefit of checking for the options' existence. The second statement above will cause an exception that will be handled by the `select_villain` method.

Here's another example:

```ruby
page.select_villain('Carnage')
page.verify_villain_is('Carnage')
```

Note that this is a good example of where it might be better to have one convenience method, perhaps called `select_and_verify_villain`.

You can also create convenience methods to select a random item from the list:

```ruby
page.select_random_villain
```

Do note that since many of these methods would benefit any select list in your application, it's likely that you would want to create helper modules and include those modules in your models.

You can run a series of checks against a select list.

```ruby
page.select_villain('Carnage')

expect(page.villain_list.length).to eq 8
expect(page.villain_list.selected_options[0].text).to eq 'Carnage'
expect(page.villain_list.selected_options.map(&:text)).to eq ['Carnage']
expect(page.villain_list.selected? 'Carnage').to be_truthy
expect(page.villain_list.value).to eq '004'

expect{ page.villain_list.select('missing_option') }.to raise_error(Watir::Exception::NoValueFoundException)

expect{ page.villain_list.clear }.to raise_error(
  Watir::Exception::Error,
  'you can only clear multi-selects')
```

That last test brings up the point of using select lists that allow multiple selections. You can do that as follows:

```ruby
page.select_physics_options 'Tachyonic Antitravel', 'Krasnikov Tubes'
expect(page.get_selected_options_for(page.physics_list)).to eq ['Tachyonic Antitravel', 'Krasnikov Tubes']
```

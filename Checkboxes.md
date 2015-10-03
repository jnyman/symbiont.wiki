Having convenience methods in place for checkboxes can make it a lot easier to deal with them.

To test this, create the following script:

```ruby
require 'symbiont'
require 'colorize'

class Practice
  attach Symbiont

  url_is 'http://localhost:9292/practice'

  checkbox :chameleoflage_armor, id: 'camoArmor'
  checkbox :camoArmor, id: 'camoArmor'

  checkbox :enable_the_sith_power_select_list, id: 'toggleSith'
  checkbox :enable_sith, id: 'toggleSith'

  checkbox :organic_circuitry, id: 'organicCircuitry'

  def check_option(label)
    signature = label.downcase.gsub(' ', '_')
    begin
      (send "#{signature}").check
    rescue NoMethodError
      puts 'ERROR: Missing Element Definition'.red
      puts "You are looking for a checkbox identified by '#{label}'."
      puts "There is no element definition for that in the #{self.class} page definition."

      puts "\nPossible Solution".cyan
      puts "Define a checkbox element with friendly name :#{signature}."
    end
  end
end

Symbiont.set_browser

page = Practice.new
page.view

page.check_option('Chameleoflage Armor')
page.check_option('Enable the Sith Power Select List')
page.check_option('Organic Circuitry')

page.check_option('Does Not Exist')
```

What this does is give you a way to check a particular checkbox, using the `check_option` method. There are a few key things to note.

First, notice that each element can be declared twice as long as it has a different friendly name. For example, the checkbox that has an id of 'camoArmor' is declared twice but with different friendly names. Why do this? There's no reason unless you are providing convenience methods like I did in this example. For example, if I wanted to use that option directly in my code, I could do this:

```ruby
page.camoArmor.check
```

A little shorter than doing:

```ruby
page.chameleoflage_armor.check
```

However the benefit of the longer form is that it matches the exact text of the option on the screen, except all lowercased and with an underscore replacing any spaces.

And that is, in fact, what the `check_option` method relies on. You can essentially pass in the exact name of the checkbox text, as it is given on screen, an the `check_option` method will create a method signature and then call that method. In this case, that method corresponds to the element declaration which Symbiont turns into an element method that you can call.

The `check_option` method does provide a means trigger an error condition if someone passes in text for a checkbox that hasn't been declared. That's what the last method call above does. Note that this error is not triggered because a checkbox with text 'Does Not Exist' does not actually exist on the page. It very well may. However no such checkbox has been declared on the model and _that_ is what triggers the error condition because it's impossible for Symbiont to interact with the checkbox in that case.

Finally do note that I'm using the colorize gem to provide a little clarity to the output. Clearly that's more an affectation than anything and should likely be used sparingly.
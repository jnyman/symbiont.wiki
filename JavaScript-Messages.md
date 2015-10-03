Symbiont provides the notion of "enclosers", which are actions that you want to take while "enclosed" in a certain context. One of the more common of those are the JavaScript pop-up message box. These days, using such pop-up boxes is generally considered to be the height of "old school" web development. Nevertheless, you'll still encounter this fairly often.

Let's say you have a form that has three buttons, which will generate an alert, a confirmation, and a prompt, respectively. You can declare those on your page definition:

```ruby
require 'symbiont'

class Practice
  include Symbiont

  url_is 'http://localhost:9292/practice'

  button :alert,   id: 'alertButton'
  button :confirm, id: 'confirmButton'
  button :prompt,  id: 'promptButton'
end
```

In order to know that it has to handle a JavaScript message box, Symbiont must have the action that will cause the JavaScript box to appear wrapped up in a 'block'. Here is an example of clicking the 'Alert' button on the web elements page which you can add to your script:

```ruby
Symbiont.set_browser

page = Practice.new
page.view

message = page.will_alert do
  page.alert.click
end

puts "The message was: #{message}."
```

Here `will_alert` is an encloser that says the action in this block (between the do...end) will cause an event and that event should be handled by the `will_alert` encloser. So read the above as "clicking the alert button on the Practice page will cause an alert message box to appear." The message from the alert box can be gathered by providing a variable to capture the results of executing the encloser.

You can do something similar with a confirmation box.

```ruby
message = page.will_confirm(true) do
  page.confirm.click
end

puts "The message was: #{message}."
```

This works largely similar to the alert handling. One difference here, beyond the fact that you use a `will_confirm` encloser is that you can pass true or false to the encloser. Since this is a confirmation box, it will have fields for "OK"/"Yes" or "Cancel"/"No". Passing `true` means you want to click the "OK" button. Passing `false` means you want to click the "Cancel" button. As before, you can get the message of the box.

Finally you can handle prompt boxes.

```ruby
response = page.will_prompt('purple') do
  page.prompt.click
end

puts "The response was: #{response}."
puts "The response message was: #{response[:message]}"
puts "The response default value was: #{response[:default_value]}"
```

This time you use a `will_prompt` encloser. The argument to the `will_prompt` encloser is the value you want to put into the prompt box text field.

As before, the box will return information. In the case of a prompt box, there are two bits of information you can get. The first is the message that was displayed in the prompt box and the second is the default value, if any, that the prompt box had. You can get these values as you can see in the example above.
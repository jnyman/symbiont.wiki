This page will document internal aspects of the Symbiont API. This refers to methods that Symbiont makes available to you that are not part of the underlying browser driver.

This page will be presented in the form of snippets of an executable script. The script will run against one of the Dialogic pages.

* [visit](#visit)
* [view](#view)
* [has_correct_url?](#has-correct-url)
* [has_correct_title?](#has-correct-title)
* [verified?](#verified)
* [displayed?](#displayed)
* [secure?](#secure)
* [asserted_url](#asserted-url)
* [url_match](#url-match)
* [asserted_title](#asserted-title)
* [url](#url)
* [title](#title)
* [markup](#markup)
* [text](#text)
* [screenshot](#screenshot)
* [run_script](#run-script)
* [JavaScript Dialogs](#javascript-dialogs)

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
 
  link :view_in_frame, id: 'framed_page'
 
  button :alert,   id: 'alertButton'
  button :confirm, id: 'confirmButton'
  button :prompt,  id: 'promptButton'
end

Symbiont.set_browser
 
page = Practice.new
```

<a name="visit"></a>
## visit

You can call `visit` to navigate to a specific page by passing in the URL. The `navigate_to` method is an alias to `visit`. Both of the following would do the same thing:

```ruby
page.visit('http://localhost:9292/practice')
page.navigate_to('http://localhost:9292/practice')
```

<a name="view"></a>
## view

The `view` method visits the page but, unlike `visit`, relies on the `url_is` assertion declaration from the model. The call to `view` returns an instance of the model. This allows you to chain methods to view if you want.

```ruby
page.view
expect(page).to be_instance_of(Practice)
```

<a name="has-correct-url"></a>
## has_correct_url?

A call to `has_correct_url?` returns true or false if the actual URL found in the browser matches the `url_matches` assertion. Given that `has_correct_url?` is a predicate method, you can also use it as the basis of a "should" check.

```ruby
expect(page.has_correct_url?).to be_truthy
page.should have_correct_url
```

<a name="has-correct-title"></a>
## has_correct_title?

A call to `has_correct_title?` returns true or false if the actual title of the current page in the browser matches the `title_is` assertion. Given that `has_correct_url?` is a predicate method, you can also use it as the basis of a "should" check.

```ruby
expect(page.has_correct_title?).to be_truthy
page.should have_correct_title
```

<a name="verified"></a>
## verified?

A call to `verified?` returns true if both `has_correct_url?` and `has_correct_title?` return true. The `verified?` action will return false if either `has_correct_url?` and `has_correct_title?` are false.

```ruby
expect(page.verified?).to be_truthy
```

<a name="displayed"></a>
## displayed?

A call to `displayed?` is similar to `verified?` except that it only checks if the page displayed in the browser has the correct URL (i.e., only if `has_correct_url?` returns true).

```
expect(page.displayed?).to be_truthy
```

<a name="secure"></a>
## secure?

A call to `secure?` returns true if the page is secure and false otherwise. This is a simple check that looks for whether or not the current URL begins with 'https'. Given that `secure?` is a predicate method, you can also use it as the basis of a "should" check.

```ruby
expect(page.secure?).to be_truthy
page.should be_secure
```

<a name="asserted-url"></a>
## asserted_url

A call to `asserted_url` returns what the `url_is` assertion is for the given model.

```ruby
expect(page.asserted_url).to eq 'http://localhost:9292/practice'
```

<a name="url-match"></a>
## url_match

A call to `url_match` returns what the `url_matches` assertion is for the given model.

```ruby
expect(page.url_match).to match /:\d{4}/
```

<a name="asserted-title"></a>
## asserted_title

A call to `asserted_title` returns what the `title_is` assertion is for the given page.

```ruby
expect(page.asserted_title).to eq 'Dialogic - Practice Page'
```

<a name="url"></a>
## url

A call to `url` returns the actual URL of the page that is displayed in the browser. The `page_url` and `current_url` actions are both aliases to `url`.

```ruby
expect(page.url).to eq 'http://localhost:9292/practice'
expect(page.page_url).to eq 'http://localhost:9292/practice'
expect(page.current_url).to eq 'http://localhost:9292/practice'
```

<a name="title"></a>
## title

A call to `title` returns the actual title of the page. The `page_title` action is an alias to `title`.

```ruby
expect(page.title).to eq 'Dialogic - Practice Page'
expect(page.page_title).to eq 'Dialogic - Practice Page'
```

<a name="markup"></a>
## markup

A call to `markup` returns all markup on a page. Generally you don't just want the entire markup but rather want to parse the output of the `markup` call. The `html` action is an alias of `markup`.

```ruby
expect(page.markup.include? '<label><strong>Selector:</strong>').to be_truthy
expect(page.markup.count '<input>').to eq 2964
expect(page.html.include? '<label><strong>Selector:</strong>').to be_truthy
```

<a name="text"></a>
## text

A call to `text` returns all text on a page. Note that this is text that is taken out of the markup context. It is unlikely you will just want the entire text but rather want to parse the output of the `text` call. The `page_text` action is an alias of `text`.

```ruby
expect(page.text.include? 'Apocalypticists').to be_truthy
expect(page.page_text.include? 'Apocalypticists').to be_truthy
```

<a name="screenshot"></a>
## screenshot

A call to `screenshot` saves a screenshot of the current browser page. Note that this will grab the entire browser page, even portions of it that are off panel and need to be scrolled to. You can pass in the path and filename of the image that you want the screenshot saved to. The `save_screenshot` action is an alias of `screenshot`.

```ruby
page.screenshot('practice_page.png')
page.save_screenshot('practice_page.png')
```

<a name="run-script"></a>
## run_script

A call to `run_script` allows you to run JavaScript against the page.

```ruby
result = page.run_script("alert('Symbiont ran a script.')")
expect(result).to be 'Symbiont ran a script.'
```
You can also use JavaScript logic.

```ruby
script = <<-JS
  return arguments[0].innerHTML
JS

result = page.run_script(script, page.view_in_frame)
expect(result).to eq 'View Weight Calculator in Frame'
```

<a name="javascript-dialogs"></a>
## JavaScript Dialogs

Symbiont does let you interact with JavaScript pop-up message boxes.

### will_alert

You can click an object that generates a JavaScript alert. You can then get the contents of the message box.

```ruby
response = page.will_alert { page.alert.click }
expect(response).to eq 'Alert Message Received'
```

### will_confirm

You can click an object that generates a confirmation message. You can specify whether the confirmation is accepted ("OK") by passing `true` or denied ("Cancel") by passing `false`. You are also able to get the message that appears in the message box.

```ruby
response = page.will_confirm(false) { page.confirm.click }
expect(response).to eq 'Confirmation Message Received'
```

### will_prompt

You can click an object that generates a prompt message. You can specify the value that will be entered at the prompt by passing it to the `will_prompt` action. You can get the message that is provided in the prompt message box as well as get whatever the default value was.

```ruby
response = page.will_prompt('magenta') { page.prompt.click }
expect(response[:message]).to eq('Favorite Color')
expect(response[:default_value]).to eq('blue')
```
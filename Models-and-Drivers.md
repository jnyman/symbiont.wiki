Here is a representation of a very simple page model:

```ruby
class Warp
  attach Symbiont

  # Assertion Declarations
  
  url_is      'http://localhost:9292/warp'
  url_matches /:\d{4}\/warp/
  title_is    'Dialogic - Warp Factor Calculator'

  # Element Declarations
  
  text_field :warp_factor,  id: 'warpInput'
  text_field :velocity,     id: 'velocityInput'
  text_field :distance,     id: 'distInput'
  table      :warp_factors, id: 'warpFactor'
end
```

The above simply shows a Ruby class. What makes it a page model is the line that says `attach Symbiont`. That line allows Symbiont to provide a lot of functionality to the class.

One example are the assertion declarations. Those allow you to specify facts about a given page or service that you can later check.

* **url_is** allows you to specify what the URL of a page should be. Symbiont can use this to navigate to the page.
* **url_matches** allows you to specify how the page can be matched. This is helpful if the URL changes after navigation, such as becoming parameterized.
* **title_is** allows you to specify what the title of a page should be. Symbiont can use this (along with the url_matches) to determine if it is on the right page.

Those methods are provided by Symbiont.

Another example are the element declarations. Those allow you to specify what web elements exist on the page, what you want to call them in your test scripts, and how the element can be found.

As just one example, the above shows that there is an element that I want to call "warp_factor". It is a text field and it can be found in the DOM by looking for the text field that has an id of "warpInput".

## Page Models Become Page Objects

The benefit of a page model is that you can create a page object from it. Symbiont is predicated upon the page object design pattern.
To turn the above into a page object, you could do this:

```ruby
Symbiont.set_browser

page = Warp.new
```

What that does is create a new instance of the `Warp` class (page model) and store it in an instance variable, `page` (page object).

Keep in mind that `attach Symbiont` line. Since that line is in place, this means the page definition can be hooked up to a browser driver. So when the page definition is created, you must tell Symbiont what that browser driver will be.

## Drivers for the Model

Symbiont does provide its own browser driver and thus you can just tell Symbiont to use it, which is what set_browser does. By default, this browser driver (which is watir-webdriver) will use Firefox. You can specify a different browser like this:

```ruby
Symbiont.set_browser :chrome

page = Warp.new
```

Or

```ruby
Symbiont.set_browser :phantomjs

page = Warp.new
```

Do note that Symbiont does not provide the drivers for you. So, for example, to use Chrome you must have the ChromeDriver installed for your operating system. The same applies to the PhantomJS browser. What Symbiont does is simply provide a mechanism for you to specify those drivers for use.

## Models are Abstractions

You don't just have to model pages on a web site. For example, here's a very simple model for a database:

```ruby
class MyDatabase
  attach Symbiont
  
  def run_query(query, db)
  end
  
  def length_of_recent_query
  end
  
  def search_recent_query(value, item)
  end
end


model = MyDatabase.new
```

In this case, you may not even need to call the `Symbiont.set_browser`.

Right now there is not a great deal of provision in Symbiont for handling non-GUI models. I have a post on [Models, Rules, and Features](http://testerstories.com/2014/11/specify-use-case-models-rules-and-features/) that gives an idea of how a model that has both GUI and non-GUI aspects can be conceptualized.
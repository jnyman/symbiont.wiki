Just to show some of the basic aspects here is a minimal way of writing a script that utilizes Symbiont:

```ruby
require 'symbiont'

class Practice
  attach Symbiont
  
  url_is 'http://localhost:9292/practice'
end

symbiont_browser_for :firefox

@browser.window.resize_to 1300, 850
@browser.window.move_to 0, 0

@page = Practice.new(@browser)
@page.view

@browser.close
```

You require the symbiont gem just as you would any other library of code.

There is a page definition provided. The reason it's a page definition is because you attached the Symbiont to it. Do note that `attach` is really just a synonym for `include`. The Symbiont module is thus being mixed-in to your page definition.

A `url_is` assertion declaration is provided by Symbiont. This lets you assert what the URL is for the page that is represented by the page definition. If this were an activity definition (such as a REST service), the URL would be indicating what call is required to access the service.

Regarding the `symbiont_browser_for` line, this is what establishes a browser instance that is being controlled by Watir-WebDriver. A few things to note about this line. You could just use this statement:

```ruby
symbiont_browser
```

That statement would default to passing `:firefox`. You can pass other browser drivers, however. For example, if you have ChromeDriver installed you could do this:

```
symbiont_browser_for :chrome
```

If you have PhantomJS drivers installed, you could do this:

```
symbiont_browser_for :phantomjs
```

Do note that both `symbiont_browser` and `symbiont_browser_for` (which you can use interchangeably) implicitly create a @browser variable. That @browser variable must be passed to the definitions when you create an instance of them.

Incidentally, you could forgo the use of the `symbiont_browser` statements and make the @browser variable explicitly instead:

```ruby
@browser = Watir::Browser.new :firefox
```

You can make calls to the browser object, as you can see with the following lines:

```ruby
@browser.window.resize_to 1300, 850
@browser.window.move_to 0, 0
```

This is essentially accessing the WebDriver window objects so that you can call methods on the window directly.

In order to begin using your page or activity definitions, you have to turn them into page or activity objects. That's essentially what the following lines do.

```ruby
@page = Practice.new(@browser)
@page.view
```

Notice here that you pass the @browser instance variable (created implicitly or explicitly) to the object. Then you can make calls that Symbiont provides to that object. In this example, the call to `view` calls down to the Watir library and tells it to navigate to the URL provided in the `url_is` assertion declaration. This will be done via whatever "symbiont browser" you specified.

A key thing to note here is that you have a `@browser` instance and a `@page` instance.
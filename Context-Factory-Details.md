Here I'll document how the context factory works. I'll do this by providing an RSpec script that you would be able to execute yourself should you want to test it out.

Here's a simple start.

```ruby
require 'symbiont'
require 'rspec'

include Symbiont::Factory

class Practice
  attach Symbiont
  url_is 'http://localhost:9292/practice'
end

class Weight
  attach Symbiont
  url_is 'http://localhost:9292/weight'
end

describe 'Context Factory' do
  before(:each) do
    Symbiont.set_browser :phantomjs
  end

  it 'will set a page instance to be used outside the factory' do
    page = on_view(Practice)
    expect(@page).to be(page)

    model = on_view(Practice)
    expect(@model).to be(model)
  end

  after(:each) do
    @browser.close
  end
end
```

What this shows you is that using a context factory produces instance variables that you can use to reference the active model. You can use either `@page` or `@model`, whichever you prefer. Both will refer to the same instance. The naming difference is simply because not all models are page objects.

From this point forward I'll only show the basic describe block, assuming that if you want to try these out, you'll paste them at the relevant places.

```ruby
describe 'Context Factory' do
  it 'uses an existing object reference with on_view' do
    page1 = on_view(Practice)
    page2 = on(Practice)
    expect(page1).to be(page2)
  end

  it 'uses an existing object reference with on' do
    page1 = on(Practice)
    page2 = on(Practice)
    expect(page1).to be(page2)
  end
end
```

What this shows you is that if you call the `on_view` or `on` factories, the instance of the model you are referring to will be remembered. So the next time you use `on`, for example, the same model will be used (as opposed to instantiating a new one).

What if you want a new instance, however?

```ruby
describe 'Context Factory' do
  it 'will not use an existing object reference with on_new' do
    page1 = on(Practice)
    page2 = on_new(Practice)
    expect(page1).not_to be(page2)
  end
end
```

This shows that you can use an `on_new` factory which will create a new instance of the model you are dealing with.

Similar to the `@page` or `@model` instance described earlier, there is another way that context is set.

```ruby
describe 'Context Factory' do
  it 'will set a context instance to be used outside the factory' do
    page = on_set(Practice)
    expect(@context).to be(page)
    expect(@page).to be(@context)
    expect(@model).to be(@context)
  end
end
```

Here you can see that a `@context` instance variable can be set if you use the `on_set` factory. When this context is established, the `@page` and `@model` will be the `@context`. Now let's consider why you would use this. First, let's make sure that `on_set` will use an existing model:

```ruby
describe 'Context Factory' do
  it 'will use an existing object reference with on_set' do
    page1 = on(Practice)
    page2 = on_set(Practice)
    expect(page1).to be(page2)
  end
end
```

Now let's see how `on_set` can be used in context.

```ruby
describe 'Context Factory' do
  it 'will use an existing context when using on after using on_set' do
    page1 = on_set(Practice)

    # page1 is context, page
    expect(@context).to be(page1)
    expect(@page).to be(page1)

    page2 = on(Weight)

    # page2 is page, but not context
    expect(@page).to be(page2)
    expect(@context).not_to be(page2)
    expect(@context).to be(page1)

    page3 = on(Practice)

    # page3 is page, and context
    expect(@page).to be(page3)
    expect(@context).to be(page3)
    expect(@context).to be(page1)

    expect(page1).not_to be(page2)
    expect(page1).to be(page3)
  end
end
```

It's best to just follow that example through and make sure you understand it. It helps to consider the factories being called in isolation:

* on_set(Practice)
* on(Weight)
* on(Practice)

Basically `page1` has set the context for the model Practice. That means the next time Practice is referenced -- in this case, with `page3` -- the same reference is used. This is the case even though there was an intervening model (Weight) created with a factory.

The same logic happens if you use the `on_new` factory, which you can see with this test:

```ruby
describe 'Context Factory' do
  it 'will use an existing context when using on_new after using on_set' do
    page1 = on_set(Practice)

    # page1 is context, page
    expect(@context).to be(page1)
    expect(@page).to be(page1)

    page2 = on_new(Weight)

    # page2 is page, page1 is context
    expect(@page).to be(page2)
    expect(@context).not_to be(page2)
    expect(@context).to be(page1)

    page3 = on(Practice)

    # page3 is page, and context
    expect(@page).to be(page3)
    expect(@context).to be(page3)
    expect(@context).to be(page1)

    expect(page1).not_to be(page2)
    expect(page1).to be(page3)
  end
end
```

Finally, what happens when you do want to stop using a context that you set? That's where `on_new` comes to the rescue.

```ruby
describe 'Context Factory' do
  it 'will clear an existing context using on_new after using on_set' do
    page1 = on_set(Practice)

    # page1 is CONTEXT, PAGE
    expect(@context).to be(page1)
    expect(@page).to be(page1)

    page2 = on_new(Practice)

    # page2 is new PAGE, CONTEXT is reset because it's the same page.
    expect(@page).to be(page2)
    expect(@context).to be_nil

    expect(page1).not_to be(page2)
  end
end
```

All of this should give you a good idea of how the context factory is used.
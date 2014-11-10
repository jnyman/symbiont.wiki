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

describe 'Context Factory' do
  before(:each) do
    symbiont_browser_for :phantomjs
  end

  it 'will set a page instance to be used outside the factory' do
    page = on_view(Practice)
    expect(@page).to be(page)

    model = on_view(Practice)
    expect(@model).to be(model)
  end
end
```

What this shows you is that using a context factory produces instance variables that you can use to reference the active model. You can use either `@page` or `@model`, whichever you prefer. Both will refer to the same instance. The naming difference is simply because not all models are page objects.

```ruby
describe 'Context Factory' do
  before(:each) do
    symbiont_browser_for :phantomjs
  end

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
  before(:each) do
    symbiont_browser_for :phantomjs
  end

  it 'will not use an existing object reference with on_new' do
    page1 = on(Practice)
    page2 = on_new(Practice)
    expect(page1).not_to be(page2)
  end
end
```

This shows that you can use an `on_new` factory which will create a new instance of the model you are dealing with.


The data setter concept builds off of the [[base data|Base Data in Models]] idea.

Start with this page model:

```ruby
require 'symbiont'

class Warp
  include Symbiont

  url_is   'http://localhost:9292/warp'

  text_field :warpFactor, id: 'warpInput'
  text_field :velocity,   id: 'velocityInput'
  text_field :distance,   id: 'distInput'
end
```

With a base data concept, you can have hashes of base data in your page model. However, as an extension of that idea, Symbiont allows you to specify that base data on the fly by simply specifying what data you want to use. Here's an example of a script that does just that:

```ruby
Symbiont.set_browser

page = Warp.new
page.view

page.using(:warpFactor => '1', :velocity => '2', :distance => '4.3')
```

Here the key is the `using` action which tells Symbiont to match up whatever data is passed in via the `using` action with element definitions. If those elements are found, they will be populated with the specified data.

You might wonder how this is better than simply using base data. After all, with that you could just do this:

```ruby
page.calculate_warp('warpFactor' => 5, 'velocity' => 5, 'distance' => '12')
```

There are a couple of differences. Note that the `using` action does not have to be run against a specific method. It is its own action that takes place in the context of a page or activity. Also note that the above use of the `calculate_warp` method does require a `BASE_DATA` hash that is merged in, to allow for the case where no data is specified at all. On the other hand, the `using` action has no provision for merging in base data.

You can decide what approach you want to use. They are not mutually exclusive.

Another thing to note about the `using` action -- as well as the base data mechanism -- is that they are predicated upon data, as opposed to actions. That means, for example, that you don't pass in actions like "click this button". However, you can indicate that you want to check a checkbox or set a radio.

Consider this page model:

```ruby
class Stardate
  include Symbiont

  url_is   'http://localhost:9292/stardate'

  text_field :stardate,  id: 'stardateValue'
  checkbox   :enable,    id: 'enableForm'
  radio      :tngEra,    id: 'tngEra'
  button     :convert,   id: 'convert'
end
```
Here's a script that would let you check the 'enable' checkbox and set the 'tngEra' radio:

```ruby
Symbiont.set_browser

page = Stardate.new
page.view
page.using(:enable => true, :tngEra => true, :stardate => '56844.9')
```

That would call up the Stardate page, check an enable form checkbox, click a radio button for the TNG era, and then enter a value in the stardate text field.

Often you will be calling methods in your models and you want those definitions to act upon some data. In some cases you may have situations where the methods should assume certain base data if no other specific data is passed in.

Here is an example page definition:

```ruby
require 'symbiont'

class Warp
  include Symbiont

  url_is   'http://localhost:9292/warp'
  title_is 'Symbiote - Warp Speed Calculator'

  text_field :warpFactor, id: 'warpInput'
  text_field :velocity,   id: 'velocityInput'
  text_field :distance,   id: 'distInput'

  BASE_DATA = {
      'warpFactor' => '1',
      'velocity'   => '2',
      'distance'   => '4.3'
  }

  def calculate_warp(data = {})
    data = BASE_DATA.merge(data)

    warpFactor.set data['warpFactor']
    velocity.set   data['velocity']
    distance.set   data['distance']
  end
end
```

The elements to note are the `BASE_DATA` constant and how that constant is used in the `calculate_warp` method. Specifically, the contents of the `BASE_DATA` will be merged into the data that is passed in.

The way Ruby merge works is that any value for entries with duplicate keys will be that of passed in data parameter. So if no data is passed in, all of `BASE_DATA` will be merged in. If data is passed in, however, that specific data will be used.

Here's an example test that references the above model:

```ruby
Symbiont.set_browser

page = Warp.new
page.view

page.calculate_warp
```

With this note that I'm simply calling `calculate_warp`. I'm not specifying any data. That means the `BASE_DATA` values will be used.

Now let's call it again, but this time changing the distance:

```ruby
page.calculate_warp('distance' => '12')
```

Here I'm saying the distance to compute for should be 12. What happens now is that the `BASE_DATA` is merged in as before, but since I have specified one data element of that base data, my specific value (12) will be used in place of the `BASE_DATA` default value (4.3). The other values will be those from the `BASE_DATA` hash.
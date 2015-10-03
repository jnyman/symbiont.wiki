The data builder module builds off of the [[data setter concept|Data Setters]]. To see how this works, start with the following page model:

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

Now to test this, use the following script:

```ruby
include Symbiont::DataBuilder

Symbiont.set_browser

page = Warp.new
page.view

page.using(data_about('alpha centauri'))
```

Here notice that the `using` action (from data setter) is being used but is also referring to another action, `data_about`.

What this is doing is telling Symbiont that you want to use a specific set of data that is given by a name (in this case, 'alpha centauri'). Note that to be able to call `data_about` directly as is done here, you must have the include line that brings in the DataBuilder module.

But where is this data coming from? Symbiont has a convention built in that if you don't tell it a specific data file to use, it will assume a file called `default.yml` that is in a `data` directory. To see this work, create a directory called `data` and put the following in a file called `default.yml`:

```yaml
alpha centauri:
  warpFactor: 1
  velocity: 2
  distance: 4.3
```

Do note that Symbiont will look for the `data` directory from where the command was issue to execute the script.

In the above example, the `data_about` action will now find the identifier called "alpha centauri". That file contains names that match element definitions on your page model. For each element, there is a data value specified.

You are able to specify specific data, just as you could with the data setter. So for example the above action could be this:

```ruby
page.using(data_about('alpha centauri', :distance => '12'))
```

Here the data set for 'alpha centauri' will be used but the value of distance in that file (4.3) will be replaced by the specified new value for distance (12).

What if you want to use a data file that is not called `default.yml`? What if, for example, I have my 'alpha centauri' data set in a file called `warp_factor.yml`. If that file is in your data directory, you could simply do this:

```ruby
page.using(data_about('warp_factor/alpha_centauri'))
```

That still assumes the `warp_factor.yml` file is in the `data` directory.

What if you have files in a different directory? You can specify a directory that the DataBuilder module should use. Let's say my `warp_factor.yml` is stored in a `common/data` directory. You can do this:

```ruby
Symbiont::DataBuilder.data_path = 'common/data'
```

Then the same line as before

```ruby
page.using(data_about('warp_factor/alpha centauri'))
```

will now look for `warp_factor.yml` in the `common/data` directory.


Finally, you can load up a specific file if you want by doing this:

```ruby
Symbiont::DataBuilder.load 'warp.yml'
```

Generally there is probably little reason to do that but it does allow you to get access to the data.
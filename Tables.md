Tables are an interesting enough element in the DOM that it makes sense to have a page devoted to them.

Start with the following test script:

```ruby
require 'symbiont'

require 'rspec'
include RSpec::Matchers

class Warp
  attach Symbiont

  url_is      'http://localhost:9292/warp'

  text_field :warp_factor,  id: 'warpInput'
  text_field :velocity,     id: 'velocityInput'
  text_field :distance,     id: 'distInput'
  table      :warp_factors, id: 'warpFactor'
end

Symbiont.set_browser

page = Warp.new
page.view
```


You can get the row count of the table:

```ruby
result = page.warp_factors.rows.length
expect(result).to eq 12
```

You can get the column count of the table:

```ruby
result = page.warp_factors.row.cells.length
expect(result).to eq 4
```

You can get the text of a given row:

```ruby
result = page.warp_factors[3].text
expect(result).to eq '2 10.079 0.028 156.91 days'
```

You can get the contents of a specific cell, keeping in mind array numbering. So the following would get you the cell contents at row 1, column 1:

```ruby
result = page.warp_factors[0][0].text
expect(result).to eq 'Warp Factor'

result = page.warp_factors[3][1].text
expect(result).to eq '10.079'
```

You can get a hash representation of the table:

```ruby
table_values = page.warp_factors.hashes

expect(table_values).to be_an Array
expect(table_values[0]).to be_a Hash
expect(table_values.length).to eq 11
expect(table_values[0]['Warp Factor']).to eq '0.5'
```

You can iterate through rows, but skip the first row. This is helpful when the first row is a header row.

```ruby
page.warp_factors.rows.each.drop(1).each do |row|
  puts row.text
  puts row.cell.text
end
```

With the table on the warp page, that will print the row text wherein you can see that no printed row contains the header row. That example also shows that if you simply output the cell text for a given row, that will be the text of the first cell in that row.

Here's an extended example where you iterate over rows and columns, put the text into an array, and flash each cell as it is checked.

```ruby
table_array = Array.new
warp_table = page.warp_factors

warp_table.rows.each do |row|
  row_array = Array.new
  row.cells.each do |cell|
    cell.flash
    row_array << cell.text
  end
  table_array << row_array
end

puts table_array.inspect
```

Let's take a look at a different table. Start with this script:

```ruby
require 'symbiont'

class Warcraft
  attach Symbiont

  url_is 'http://localhost:9292/warcraft'

  table :race_table,  class: 'wowClassTable', index: 0
  table :class_table, class: 'wowClassTable', index: 1
end

symbiont_browser

page = Warcraft.new
page.view
```

You can easily print the contents of a table. In this case:

```ruby
puts page.class_table.text
```

Now let's say that you want to grab just the first column of text.

```ruby
page.race_table.trs.each do |tr|
  puts tr.cell.text
end
```

If I wanted to get the second column of text, I could do this:

```ruby
page.race_table.trs.each do |tr|
  puts tr.cell(index: 1).text
end
```

I can easily get the count of rows:

```ruby
rows = page.race_table.rows
puts rows.count
```

I can simplify slightly an example I showed earlier, with the previous table, in terms of getting the contents of the rows being put into an array. This time I'll only grab the first column:

```ruby
race_array = Array.new
rows = page.race_table.rows

rows.count.times do |current|
  next if current == 0
  race_array << rows[current].cell.text
end

puts race_array.inspect
```

Now let's say I wanted to get an array of the table but I want that array to contain the URL that is present for each 'View' link in the table rather than just giving me the text itself. I could do something like this:

```ruby
race_table_array = Array.new
rows = page.race_table.rows

rows.each do |row|
  race_array = Array.new
  row.cells.each do |cell|
    if cell.a(text: 'View').exists?
      race_array << cell.a(text: 'View').href
    else
      race_array << cell.text
    end
  end
  race_table_array << race_array
end

puts race_table_array.inspect
```

Or I could opt for a slightly more functional style and do the same thing this with:

```ruby
race_table_array = Array.new
rows = page.race_table.rows

result = rows.map do |row|
  row.cells.map do |cell|
    cell.a(text: 'View').exists? ?  cell.a(text: 'View').href : cell.text
  end
end

puts result.inspect
```

This gives you some idea of how you can get information from tables.
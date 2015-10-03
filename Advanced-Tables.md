You can do some fairly clever things by adding to the table functionality provided by Watir itself. Let's say I want to be able to create a column hash so that I can more easily represent table rows in my test logic. First let's start with this script:

```ruby
require 'symbiont'

module Watir
  class Table
    def get_column(column_name)
      self.get_column_names.index(column_name)
    end

    def get_column_names
      column_names = Array.new
      self.ths.each do |heading|
        column_names.push heading.text
      end
      column_names
    end

    def row_count
      self.trs.size
    end

    def column_count
      self.row.cells.length
    end

    def get_cell_data(row, col)
      if col.is_a? String then
        col = get_column(col)
      end
      self.tr(:index => row).td(:index => col).text
    end
  end
end

class Warcraft
  attach Symbiont

  url_is 'http://localhost:9292/warcraft'

  table :race_table,  class: 'wowClassTable', index: 0
  table :class_table, class: 'wowClassTable', index: 1
end

Symbiont.set_browser

page = Warcraft.new
page.view
```

Now let's put the following in place to create a hash of the columns for the race table:

```ruby
list_of_columns = 'Race;Faction;Link'
column_hash = Hash.new
list_of_columns.split(';').each do |column|
  column_hash.merge!(column => page.race_table.get_column(column))
end

puts column_hash
```

Now let's see how I could query the table for a particular row.

```ruby
row = -1
for i in (1...page.race_table.row_count)
  if page.race_table.get_cell_data(i, column_hash['Race']) == 'Worgen' then
    row = i
    break
  end
end

puts row
```

This would get you row 6, which is the row (counting the header) that lists Worgen under the Race column.

Now let's say I want to use the `row` information I just got along with the `column_hash` to tell me what the Faction is for a Worgen. I could do this:

```ruby
faction_value = page.race_table.get_cell_data(row, column_hash['Faction'])
puts actual_faction
```

If you are willing to add some substantial code to Watir you could allow for a statement like this:

```
puts page.race_table.get_row({'Race' => 'Worgen'})
```

What that would do is get me the entire row for the entry where "Worgen" matches the "Race" column. It would also return the number of matches. To make this work you have to update Watir::Table so it has the following method:

```ruby
module Watir
  class Table
    ...
	
    def get_row(search_hash, verification_type=true)
      output_hash = Hash.new
      array_table = self.to_a
      columns = self.get_column_names
      match_count = 0
      first_match = -1
      for i in 0...array_table.size
        row_found_it = 1
        search_hash.each_pair do |key,value|
          if (array_table[i][columns.index(key)] =~ /^#{value}$/).nil? then
            row_found_it = row_found_it * 0
          end
        end
        if row_found_it == 1 then
          match_count = match_count + 1
          if first_match == -1 then
            first_match = i
            columns.each do |column|
              output_hash.merge!(column => array_table[i][self.get_column(column)] )
            end
          end
        end
      end
      return output_hash, match_count
    end
  end
end
```

If there is more than one row that matches the criteria, the match count will be the count of however many were matched but do note that only the first one matched will be returned.

You can do more clever things if you're willing to use tools to help you. For example, consider the following script:

```ruby
require 'symbiont'
require 'nokogiri'

module Watir
  class Table
    def row_count
      self.trs.size
    end

    def column_count
      self.row.cells.length
    end

    def to_a
      doc = Nokogiri::HTML.parse(self.html)
      dataArray = Array.new()
      doc.xpath('//td').each do |element|
        dataArray << (element.text)
      end
      table_array = Array.new
      for i in (0...self.row_count)
        tinyArray = Array.new
        for j in (0...self.column_count)
          tinyArray << dataArray[0]
          dataArray.delete_at(0)
        end
        table_array << tinyArray
      end
      table_array
    end
  end
end

class Warcraft
  attach Symbiont

  url_is 'http://localhost:9292/warcraft'

  table :race_table,  class: 'wowClassTable', index: 0
  table :class_table, class: 'wowClassTable', index: 1
end

Symbiont.set_browser

page = Warcraft.new
page.view
```

Here I've provided a `to_a` method for a Watir table element. This requires the use of [Nokogiri](http://www.nokogiri.org/). To see this in action, simply do this:

```ruby
table_array = page.race_table.to_a
puts table_array.inspect
puts table_array[0][0]
puts table_array.size
```

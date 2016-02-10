# Rails

## Associations
#### Dependent: Nullify
```ruby
has_many :survey_enrollments, :dependent => :nullify
```
[sets foreign key to nil on delete](http://api.rubyonrails.org/classes/ActiveRecord/Associations/ClassMethods.html)

Nice when you want to retain data, but don't want to retain the association.
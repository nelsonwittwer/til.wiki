#Rspec

### Shared Contexts
[Share Context](https://www.relishapp.com/rspec/rspec-core/docs/example-groups/shared-context) is a great way to repurpose specs that need to be run in multiple contexts. Rather than duplicate specs, this helps reduce clutter and DRY up your test suite.

```ruby
  ::RSpec.shared_context "life cycle events" do
    let(:user) { nil } #pass in user with the include_context block

    it 'does a thing'
      expect {user}.to change { something }.by(1)
    end
  end

describe ::User do
  include_context "life cycle events" { 
    let(:user) { ::FactoryGirl.create(:user) }
  }
end
```

Using this block to pass in the user variable allows you to customize the shared context.

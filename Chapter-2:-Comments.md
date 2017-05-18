## 2.1 A comments model.

Lets start by generating our comments model:
```$ rails g model comment post:belongs_to author:references```

### 2.1.1 An augmented comments migration

Since we want `comment.author` to refer to the users table we need to modify the generated migration somewhat:

```RUBY
class CreateComments < ActiveRecord::Migration[5.1]
  def change
    create_table :comments do |t|
      t.belongs_to :post, foreign_key: true
      t.references :author, foreign_key: { to_table: :users }
      t.timestamps
    end
  end
end
```

We can then apply the migration with `rails db:migrate`.

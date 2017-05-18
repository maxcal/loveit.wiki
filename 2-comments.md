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


### 2.1.2 Associating comments, users and posts.

Lets start by creating some failing specs:

```RUBY
# spec/models/comment_spec.rb
require 'rails_helper'

RSpec.describe Comment, type: :model do
  it { should belong_to(:author).class_name('User') }
  it { should belong_to(:comment) }
  it { should validate_presence_of(:body) }
end
```

```RUBY
# spec/models/post_spec.rb
require 'rails_helper'

RSpec.describe Post, type: :model do
  # ...
  it { should have_many :comments }
end

```

```RUBY
# spec/models/user_spec.rb
require 'rails_helper'

RSpec.describe User, type: :model do
  # ...
  it { should have_many :comments }
end
```
```RUBY
# spec/factories/users.rb
FactoryGirl.define do
  factory :comment do
    post
    author
    body { FFaker::CheesyLingo.sentence }
  end
end
```

### 2.1.3 Passing the specs

```RUBY
# app/models/comment.rb
class Comment < ApplicationRecord
  belongs_to :post
  belongs_to :author, class_name: 'User'
  validates_presence_of :body
end
```

```RUBY
# app/models/post.rb
class Post < ApplicationRecord
  # ...
  has_many :comments
end
```

```RUBY
# app/models/user.rb
class User < ApplicationRecord
  # ...
  has_many :comments, foreign_key: 'author_id'
end
```

## 2.2 Authorizing comments

When using Pundit we authorize resources by creating policies. The rules for our comments are near identical to the rules for posts:

- Any user can comment
- Authors can modify and destroy their own comments

The failing spec:

```RUBY
require 'rails_helper'
require 'pundit/rspec'

RSpec.describe CommentPolicy, type: :policy do

  let(:user) { User.new }

  subject { described_class }

  permissions ".scope" do
    it "allows all the comments" do
      expect(policy_scope(User.new).resolve).to eq Comment.all
    end
  end

  permissions :show? do
    it "allows comments to be viewed" do
      expect(subject).to permit(User.new, Comment.new)
    end
  end

  permissions :create? do
    it "allows any user to create comments" do
      expect(subject).to permit(User.new)
    end
  end

  permissions :update? do
    it "does not allow any user to update comments" do
      expect(subject).to_not permit(User.new, Comment.new)
    end
    it "allows authors to update comments" do
      comment = Comment.new(author: User.new)
      expect(subject).to permit(comment.author, comment)
    end
  end

  permissions :destroy? do
    it "does not allow any user to destroy comments" do
      expect(subject).to_not permit(User.new, Comment.new)
    end
    it "allows authors to destroy comments" do
      comment = Comment.new(author: User.new)
      expect(subject).to permit(comment.author, comment)
    end
  end
end
```

The Policy:

```RUBY
class CommentPolicy < ApplicationPolicy
  class Scope < Scope
    def resolve
      scope.all
    end
  end

  def index?
    true
  end

  def show?
    true
  end

  def create?
    true
  end

  def update?
    author?
  end

  def destroy?
    author?
  end

  private

  def author?
    record.author == user
  end
end
```


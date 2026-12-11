---
title: Directory Layout
parent: The Guide
nav_order: 2
---

# Directory Layout

What lives where under `app/`, `config/` and `lib/`.

## The app directory

> **TODO:** Describe how you handle this.

## Extra directories

> **TODO:** Describe how you handle this.

## Namespaced classes

Define a class in a namespace inside a `module` block, e.g. `module Posts` and then `class CommentsController`. You MUST NOT use the short form, `class Posts::CommentsController`. Inside the block, Ruby looks up constants in `Posts` first, so the class can refer to its neighbours by their short names, e.g. `BaseController`. The short form skips `Posts`, so the same reference fails or finds a different class. Enable RuboCop's `Style/ClassAndModuleChildren` to check it. See [Tooling and CI: Nested modules](../tooling/#nested-modules).

```ruby
module Posts
  class CommentsController < BaseController
    # ...
  end
end
```

Use the full name everywhere outside the namespace, e.g. `Posts::CommentsController` in a spec or a route.

## Concerns

Use a concern to group the code for one feature, when it could be shared with other classes or you might want to remove it all at once later. Name the concern after what it does.

Put a shared concern in the `concerns/` directory of the classes that include it, e.g. `app/models/concerns/`, `app/controllers/concerns/`, `app/forms/concerns/` or `app/actions/concerns/`. Rails loads every `app/*/concerns/` directory as a root, so a concern there has no `Concerns::` namespace, e.g. `ValidatedCallable` in `app/actions/concerns/validated_callable.rb`. If only one class uses the code, write it in a `concerning` block in that class instead. It stays grouped and easy to remove, without a separate file.

```ruby
class Post < ApplicationRecord
  concerning :Publishing do
    included do
      scope :recently_published,
        -> { published.where(published_at: 1.week.ago..) }
    end

    def recently_published?
      published? && published_at >= 1.week.ago
    end
  end
end
```

A shared concern MUST NOT read the instance variables of the classes that include it, e.g. `@record` in a controller. It can't know which class includes it, or whether that class has set them yet. Call a method instead, e.g. `current_user` in [`PunditPolicies`](../gems/pundit/#forms), or pass the value in. A concern MAY keep its own instance variables, e.g. to memoise a value it works out.

A shared concern MUST NOT call a method that each class including it has to write, unless the concern defines that method too. A reader then sees every method the concern depends on in the concern itself.

When there's a sensible default, return it from the method, e.g. `after_not_authorized_error_path` returns `root_path` in [`PunditAuthorization`](#gem-setup). A class that needs a different value overrides it.

When each class has to provide its own, raise `NotImplementedError` from the method, and say what it has to return. A class that forgets it then fails with an error that names the method, not a `NoMethodError` from somewhere inside the concern. A `PostLinks` decorator concern calls `post`, and each decorator that includes it provides `post` in its own way, e.g. with `decorates_association :post`, or a method of its own. A class's own methods come before an included module's, so its `post` always wins over the concern's.

```ruby
# app/decorators/concerns/post_links.rb
module PostLinks
  extend ActiveSupport::Concern

  def post_link
    post.link
  end

  def post
    raise NotImplementedError, "#{self.class.name} must define #post, returning a decorated Post"
  end
end
```

```ruby
class CommentDecorator < ApplicationDecorator
  include PostLinks

  ### Post ###

  decorates_association :post
end
```

A shared concern MAY call a method that a base class or a gem provides, e.g. `current_user` from Devise, or `devise_controller?` in `PunditAuthorization`. No class has to write it, so the concern doesn't need a default. A default would also hide the real method. You MUST NOT include such a concern in a class that doesn't have the method. It would fail only when the concern calls it.

You SHOULD include a shared concern only in the classes that need it. A class that doesn't use it would still get its methods and callbacks. Include a concern in a base class when every class that inherits from it needs it, e.g. [gem setup](#gem-setup) in `ApplicationController`. Also include it in a base class when the base class overrides the concern's methods for the classes that inherit from it, e.g. an `after_` path method that returns `post_path(@post)`. Each class would otherwise have to repeat the override. See [Controllers and Routes: Other services failing](../controllers/#other-services-failing). You MAY also include it in a base class when nearly every class that inherits from it needs it, e.g. ten nested controllers use it and one doesn't. One `include` is then easier to keep than ten.

### Gem setup

Gem setup is a good fit for a concern. Put every `include`, callback, error handler and helper a gem adds to a base class in one concern, then include that concern in the base class. All of the gem's setup is then in one file. To remove the gem, delete the file and the line that includes it.

For [Pundit](../gems/pundit/), put `Pundit::Authorization`, its `verify_authorized` check and the `rescue_from` for `Pundit::NotAuthorizedError` in a `PunditAuthorization` concern, in `app/controllers/concerns/pundit_authorization.rb`. Name the concern after the gem's own module, so it is easy to find.

```ruby
module PunditAuthorization
  extend ActiveSupport::Concern

  included do
    include Pundit::Authorization

    after_action :verify_authorized,
      unless: :devise_controller?

    rescue_from Pundit::NotAuthorizedError,
      with: :handle_not_authorized_error
  end

  private

  def handle_not_authorized_error
    redirect_to after_not_authorized_error_path,
      alert: "You are not authorized to perform this action."
  end

  def after_not_authorized_error_path
    root_path
  end
end
```

```ruby
class ApplicationController < ActionController::Base
  include PunditAuthorization

  before_action :authenticate_user!
end
```

## lib and config

> **TODO:** Describe how you handle this.

## Testing

See [Testing: Directory Layout](../../testing/directory-layout/).

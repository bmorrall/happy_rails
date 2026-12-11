---
applyTo: "**"
---

# Rails conventions

This is a Rails app that follows the Happy Rails conventions:
https://bmorrall.github.io/happy_rails/

Follow these rules for all changes. Area-specific rules are in `.github/instructions/`. To set up the app for these rules, e.g. when `ApplicationAction` does not exist yet, use the `happy-rails-setup` skill in `.github/skills/happy-rails-setup/`.

## Key words

- Read a rule in the `happy_*.instructions.md` files and the `happy-rails-setup` skill that is a plain imperative, e.g. "Use `resources`", as a rule with no exceptions.
- Read "MUST NOT" as a prohibition with no exceptions, as described in BCP 14 (RFC 2119, RFC 8174), e.g. "You MUST NOT use `permit!`".
- Read "SHOULD" and "SHOULD NOT" as the default, as described in BCP 14. Break it only when you can state the reason.
- Read "MAY" as allowed, not required, as described in BCP 14.
- Read these words as key words only when they are in capitals.

## General

- TODO: State the guiding principles in short imperative sentences, e.g. "Prefer Rails defaults over extra gems."
- Match the style of the surrounding code.
- Name an error class after its failure, and end the name in `Error`, e.g. `Posts::SendNewsletter::ServiceError`. You MAY leave out the suffix when the name alone says what went wrong, e.g. `NewsletterClient::NotFound`, `Unauthorized` or `RateLimited`. Keep it when the name without it reads as a thing, e.g. `ServiceError`, not `Service`, or clashes with one of Ruby's names, e.g. `TimeoutError`, not `Timeout`.
- You MUST NOT add a method, scope, permission, route or option that nothing uses yet, e.g. `PostPolicy#destroy?` when no controller, form, view or decorator checks it.

## The signed-in user

- Only use the signed-in user, e.g. `current_user`, in controllers, forms, views and helpers. You MUST NOT use it in models, actions, jobs, mailers or view components.
- When code outside a request needs a user, pass the user in as an argument named after the role it plays in the task, e.g. `Posts::PublishPost.call(post, publisher: current_user)`, not `current_user:` or `user:`.
- You MUST NOT reach the signed-in user through a global, e.g. `Current.user` from `ActiveSupport::CurrentAttributes`.

## Personas

- Think of users as personas. A persona is a role that lets a user take certain actions on certain records. A role can apply to the whole app, e.g. a role or a flag on the user, or to one record the user is given, e.g. as the record's owner or through a membership. A role on a parent record can cover the records inside it, e.g. a Magazine Editor can edit every post in the magazine they were added to.
- Use only the roles, groups and personas the app already has. You MUST NOT add one that the task does not ask for.
- Treat a signed-in user with no role as the User persona, and a visitor who has not signed in as the Guest persona.
- Rank the app's persona groups from most access to least, with the Users group and then the Guest last. Personas inside each group also have a fixed rank. Take the ranks from the app, e.g. the order of persona contexts in its existing specs.
- Only add a persona with more than one role when it changes the outcome, compared with the persona with only its highest role.
- Put a persona with more than one role in the group of its highest role, straight after the persona with only that role.
- List personas in rank order everywhere, e.g. in permission checks.

## Project layout

- Group the code for one feature in a concern when it could be shared with other classes or removed all at once later. Name the concern after what it does, and put it in the `concerns/` directory of the classes that include it, e.g. `app/models/concerns/`, `app/controllers/concerns/`, `app/forms/concerns/` or `app/actions/concerns/`.
- When only one class uses the code, write it in a `concerning` block in that class instead of a separate concern file, e.g. `concerning :Publishing do` in `Post`, with the `published` scope and `publish` method inside it.
- A shared concern MUST NOT read the instance variables of the classes that include it, e.g. `@record` in a controller. Call a method instead, e.g. `current_user`, or pass the value in. A concern MAY keep its own instance variables, e.g. to memoise a value it works out.
- A shared concern MUST NOT call a method that each class including it has to write, unless the concern defines that method too.
- When a method the concern calls has a sensible default, return it from the concern's method, and let a class override it, e.g. `after_not_authorized_error_path` returning `root_path` in `PunditAuthorization`.
- When each class has to provide its own, raise `NotImplementedError` from the concern's method, and say what it has to return, e.g. `def post` raising `NotImplementedError, "#{self.class.name} must define #post, returning a decorated Post"` in a `PostLinks` decorator concern, with `decorates_association :post` in `CommentDecorator`.
- A shared concern MAY call a method that a base class or a gem provides, e.g. `current_user` from Devise, without a default in the concern. You MUST NOT include such a concern in a class that doesn't have the method.
- You SHOULD include a shared concern only in the classes that need it, so a class doesn't get methods and callbacks it doesn't use.
- Include a shared concern in a base class when every class that inherits from it needs it, e.g. `PunditAuthorization` in `ApplicationController`, or when the base class overrides the concern's methods for the classes that inherit from it, e.g. an `after_` path method that returns `post_path(@post)` in `Posts::BaseController`. You MAY also include it in a base class when nearly every class that inherits from it needs it, e.g. ten nested controllers use it and one doesn't. One `include` is then easier to keep than ten.
- Put every `include`, callback, error handler and helper a gem adds to a base class in one concern named after the gem's module, and include that concern in the base class, e.g. `PunditAuthorization` in `app/controllers/concerns/pundit_authorization.rb` with `include Pundit::Authorization`, `after_action :verify_authorized` and `rescue_from Pundit::NotAuthorizedError, with: :handle_not_authorized_error`, included in `ApplicationController`.
- TODO: List where each kind of code belongs.

## Before you finish

- TODO: List the commands an agent has to run before it says a change is done, e.g. the linter.

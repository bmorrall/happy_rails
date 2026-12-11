---
title: Controllers and Routes
parent: The Guide
nav_order: 9
---

# Controllers and Routes

How requests are routed and handled.

## RESTful resources

Define the standard actions in this order:

1. `index`
2. `show`
3. `new`
4. `edit`
5. `create`
6. `update`
7. `destroy`

This is the order the Rails scaffold generator uses. Leave out any action the resource doesn't need, but keep the rest in this order.

Put a comment above each action with the route it handles, in the same format as the Rails scaffold generator, but with the param name (e.g. `:id`) in place of an example value.

```ruby
class PostsController < ApplicationController
  # GET /posts
  def index
  end

  # GET /posts/:id
  def show
  end

  # GET /posts/new
  def new
  end

  # GET /posts/:id/edit
  def edit
  end

  # POST /posts
  def create
  end

  # PATCH /posts/:id
  def update
  end

  # DELETE /posts/:id
  def destroy
  end
end
```

See [Testing: Controllers and Routes](../../testing/controllers/#restful-resources) for the request specs.

## Instance variables

Only set instance variables in an action, or in a callback whose name starts with `set_`, e.g. `set_post`. You MUST NOT set them in other private methods, in other callbacks, or in a memoised reader like `@post ||= Post.find(params[:id])`. Then you can find where every instance variable a view uses comes from: in the action itself, or in a `set_` callback listed at the top of the controller.

```ruby
class PostsController < ApplicationController
  before_action :set_post,
    only: %i[show edit update destroy]

  # GET /posts
  def index
    @posts = Post.all
  end

  # GET /posts/:id
  def show
  end

  private

  def set_post
    @post = Post.find(params[:id])
  end
end
```

You SHOULD NOT add a `helper_method` to a controller. The view reads instance variables, and a partial gets them as locals, e.g. `render "form", post: @post`. Then the template shows where each value comes from.

### Private methods

An action can call a private method to do some work that has nowhere else to live, e.g. call a service, or query the database and build a lookup hash. Pass it the values it needs as arguments. You MUST NOT read instance variables in it. Treat it like a utility method: values go in, and a result comes out.

The action then shows what each call depends on. The method works the same from any action, and you can move it to a concern or a class of its own without changing it.

```ruby
class PostsController < ApplicationController
  # GET /posts
  def index
    @posts = Post.all
    @comment_counts = count_comments(@posts)
  end

  private

  def count_comments(posts)
    Comment.where(post: posts).group(:post_id).count
  end
end
```

When the method reads `@posts` itself, the action no longer shows what the query depends on, and the method only works after `@posts` is set:

```ruby
class PostsController < ApplicationController
  # GET /posts
  def index
    @posts = Post.all
    @comment_counts = count_comments
  end

  private

  # Don't do this
  def count_comments
    Comment.where(post: @posts).group(:post_id).count
  end
end
```

This covers private methods an action calls. A `set_` callback has no arguments, so it reads the records earlier callbacks set, e.g. `@post` in `set_newsletter_stats`. A helper method returns a value the action set, e.g. `@newsletter_stats[post.newsletter_id]` in `newsletter_stats_for(post)`.

## Values from services

When a page shows a value read from another service, e.g. a newsletter's open rate, read it in the action or a `set_` callback, before the view renders. Call the service from a private method, and assign the value to an instance variable.

The action then shows every request the page makes. An error from the service is raised before any of the page renders, so the controller can rescue it.

```ruby
class PostsController < ApplicationController
  # GET /posts/:id
  def show
    @newsletter_stats = fetch_newsletter_stats(@post)
  end

  private

  def fetch_newsletter_stats(post)
    NewsletterClient.new.fetch_stats(post.newsletter_id) if post.newsletter_id?
  end
end
```

When a template, a helper or a decorator's context needs a service value, a helper method MAY give it. It only returns the value the action read:

```ruby
class PostsController < ApplicationController
  helper_method :newsletter_stats

  # GET /posts/:id
  def show
    @newsletter_stats = fetch_newsletter_stats(@post)
  end

  private

  attr_reader :newsletter_stats

  # ...
end
```

The helper method MUST NOT call the service. The view then decides when the request is made, and an error from the service stops the page halfway through rendering:

```ruby
class PostsController < ApplicationController
  helper_method :newsletter_stats

  # ...

  private

  # Don't do this
  def newsletter_stats
    @newsletter_stats ||= NewsletterClient.new.fetch_stats(@post.newsletter_id)
  end
end
```

When a list shows a value for each record, read them all in one call, e.g. `NewsletterClient#fetch_all_stats`. You SHOULD give the view a helper method that looks up one record's value, e.g. `newsletter_stats_for(post)`. The template then doesn't need to know the keys. You MUST NOT make one request for each record.

When a response includes a service's reply, in any format, build the response from the fields the client needs, in a serialiser or inline, e.g. with `render json:`. You MUST NOT render the reply as it is, e.g. `render json: newsletter_stats`, `render xml: newsletter_stats` or `newsletter_stats.to_h`. The reply takes its shape from the other service's API. Rendered as it is, every field reaches your client, including the other service's own IDs, and a change to that API changes yours.

```ruby
module Api
  module V1
    class PostsController < ApiController
      # GET /api/v1/posts/:id
      def show
        newsletter_stats = fetch_newsletter_stats(@post)

        render json: { id: @post.id, title: @post.title, open_rate: newsletter_stats&.open_rate }
      end

      # ...
    end
  end
end
```

```ruby
# Don't do this
render json: { id: @post.id, title: @post.title, newsletter_stats: }
```

See [Patterns: Values from Services](../../patterns/values-from-services/) for examples and other options.

## Success and failure

An action that changes a record, e.g. `create` or `update`, can succeed or fail. Write the happy case first, in an `if`, and the failure case in the `else`. Then each action reads the same way: what happens when it works, then what happens when it doesn't.

When the action fails and shows the form again, render it with `status: :unprocessable_content`. The form then shows the errors, and Turbo knows the request failed. On Rack before 3.1, use `:unprocessable_entity`, which is the older name for the same status. `:unprocessable_content` raises an error there. When there's no form to show, redirect instead, with a message that says what went wrong.

```ruby
class PostsController < ApplicationController
  # POST /posts
  def create
    @post = Post.new(post_params)

    if @post.save
      redirect_to @post,
        notice: "Post was created."
    else
      render :new,
        status: :unprocessable_content
    end
  end

  # PATCH /posts/:id
  def update
    if @post.update(post_params)
      redirect_to @post,
        notice: "Post was updated."
    else
      render :edit,
        status: :unprocessable_content
    end
  end
end
```

Publishing a post has no page of its own to show again, so a failure redirects back to the post.

```ruby
module Posts
  class PublicationsController < BaseController
    # POST /posts/:post_id/publication
    def create
      @publish_post_form = PublishPostForm.new(@post, current_user)

      if @publish_post_form.submit
        redirect_to @post,
          notice: "Post was published."
      else
        redirect_to @post,
          alert: "Post could not be published."
      end
    end
  end
end
```

When the action submits a [form](../forms/) and needs the result, assign the result of `submit` in the `if`, in brackets, e.g. `if (post = @create_post_form.submit)`. Use it only in the happy case. When it doesn't need the result, you MUST NOT assign it, e.g. `if @archive_post_form.submit`. The brackets show the `=` is meant, not a typo for `==`.

`submit` returns `false` when it fails. Assigned in the `if`, the result is only used once you know it worked, so a failed submit can't reach code that expects the resource.

```ruby
class PostsController < ApplicationController
  # POST /posts
  def create
    @create_post_form = CreatePostForm.new(Post.new, current_user, post_params)

    if (post = @create_post_form.submit)
      redirect_to post,
        notice: "Post was created."
    else
      render :new,
        status: :unprocessable_content
    end
  end
end
```

```ruby
# Don't do this
result = @share_post_form.submit
@preview_url = preview_post_url(result.post, token: result.token)

if result
  # ...
```

## Flash messages

Pick one pattern for flash messages in each app, and use it in every controller. The guide doesn't choose the wording for you. The Rails scaffold's `"Post was successfully created."` works, and so does a shorter `"Post was created."`. What matters is that every message follows the same pattern, so the app reads as one piece and the request specs know what to expect.

Use the same flash key for every success message, and the same one for every failure. Rails' `notice` and `alert` are the easy choice, because the scaffold's layout and Devise already use them.

Set a flash when the action redirects, so the user knows what happened. You MUST NOT set one when the action renders the form again. The form's errors already say what went wrong.

This guide uses `notice: "Post was created."` for success, and `alert: "Post could not be published."` for a failure that redirects.

## Nested resources

Put controllers for a nested resource in a module named after the parent controller. Comments on a post go in `Posts::CommentsController`, in `app/controllers/posts/comments_controller.rb`. In the routes, put the nested resources in a `scope module:` block inside the parent resource.

```ruby
resources :posts do
  scope module: :posts do
    resources :comments, only: %i[index create]
  end
end
```

Each module has a `BaseController` that the nested controllers inherit from. It loads the parent record and checks that the current user can see it, so the nested controllers don't repeat that work. The base controller has no actions of its own, and no routes point to it.

The check on the parent doesn't count as the action's own check. Being able to see a post doesn't mean a user can comment on it, so each nested action still starts with its own authorisation check. For how to do this with Pundit, see [Pundit: Nested resources](../gems/pundit/#nested-resources).

```ruby
module Posts
  class BaseController < ApplicationController
    before_action :set_post

    private

    def set_post
      @post = Post.find(params[:post_id])
      # Check the current user can see @post
    end
  end
end
```

```ruby
module Posts
  class CommentsController < BaseController
    # GET /posts/:post_id/comments
    def index
      @comments = @post.comments
    end

    # POST /posts/:post_id/comments
    def create
    end
  end
end
```

Nested controllers follow the same action order and route comments as any other controller.

## Non-CRUD actions

Avoid adding custom actions to a resource controller. Most custom actions are a change to the resource that can be modelled as a resource of its own.

Make the action a new controller with a `create` action instead. Use the same module and `BaseController` pattern as a nested resource. To publish a post, add `Posts::PublicationsController` in `app/controllers/posts/publications_controller.rb`, rather than a `publish` action on `PostsController`.

```ruby
resources :posts do
  scope module: :posts do
    resource :publication, only: :create
  end
end
```

```ruby
module Posts
  class PublicationsController < BaseController
    # POST /posts/:post_id/publication
    def create
    end
  end
end
```

### Custom actions

If you do add custom actions to a controller, put them below the standard actions, in alphabetical order. Give each one a route comment.

```ruby
class PostsController < ApplicationController
  # GET /posts/:id
  def show
  end

  # DELETE /posts/:id
  def destroy
  end

  # POST /posts/:id/duplicate
  def duplicate
  end

  # GET /posts/:id/preview
  def preview
  end
end
```

## Response formats

Each controller has a default format that fits what it's for: HTML for pages, JSON for APIs, and so on. Leave the default format out of route comments.

When an action also responds to another format, add a second route comment with the format extension, below the default route.

```ruby
class PostsController < ApplicationController
  # GET /posts
  # GET /posts.json
  def index
  end

  # GET /posts/:id
  # GET /posts/:id.json
  # GET /posts/:id.pdf
  def show
    respond_to do |format|
      format.html
      format.json
      format.pdf do
        pdf = PostPdf.new.render(@post)
        send_data pdf, filename: "#{@post.slug}.pdf"
      end
    end
  end
end
```

An API's default format is JSON, so its route comments have no extension.

```ruby
module Api
  module V1
    class PostsController < ApiController
      # POST /api/v1/posts
      def create
        @post = Post.new(post_params)

        if @post.save
          render :show, status: :created, location: api_v1_post_url(@post)
        else
          # ...
        end
      end

      # DELETE /api/v1/posts/:id
      def destroy
        @post.destroy!
        head :no_content
      end
    end
  end
end
```

See [Testing: Controllers and Routes](../../testing/controllers/#response-formats) for the request specs, and [Testing: RSpec](../../testing/gems/rspec/#responses) for checking a header the action sets, e.g. the PDF's filename or the new post's `Location`.

### Turbo Streams

Treat a Turbo Stream response as an extra on top of HTML, not a replacement. Every action that responds with a Turbo Stream also keeps its HTML response, usually the redirect from the scaffold. Put `format.html` first in the `respond_to` block. Then the action still works without JavaScript, and for any request that doesn't ask for a stream.

Turbo asks for a stream with the `Accept` header, not a format extension, so the URL doesn't change. You MUST NOT add a second route comment for it.

Turbo Drive and Turbo Frames request plain HTML, so they need nothing extra.

```ruby
module Posts
  class CommentsController < BaseController
    # POST /posts/:post_id/comments
    def create
      @comment = @post.comments.build(comment_params)

      respond_to do |format|
        if @comment.save
          format.html do
            redirect_to @post,
              notice: "Comment was created."
          end
          format.turbo_stream
        else
          format.html do
            render :new,
              status: :unprocessable_content
          end
        end
      end
    end
  end
end
```

## Strong parameters

If you use Pundit, put the main app's permitted attributes in the policy instead, and have `post_params` call Pundit. See [Pundit: Strong parameters](../gems/pundit/#strong-parameters). The `require` and `permit` rules below are for apps without Pundit, and for other APIs in an app with Pundit.

Nest a resource's params under its singular name: `post` for `PostsController`, `comment` for `Posts::CommentsController`. This is the key Rails form helpers use for a model, so `form_with model: @post` sends the right params with no extra setup.

Read the params in a private method named after the resource, e.g. `post_params`. Use `params.require` with the singular name, then `permit` each attribute the action accepts. You MUST NOT use `permit!` or pass through a whole hash. A new column then can't be set from a request until you add it to the list.

You MUST NOT call `permit` on `params` itself, e.g. `params.permit(:page)`. The top level also holds keys Rails adds, e.g. `controller`, `action` and `format`, so it would raise on [unpermitted parameters](#unpermitted-parameters). Read a single value with `params[:page]`.

```ruby
class PostsController < ApplicationController
  # POST /posts
  def create
    @post = Post.new(post_params)
    # ...
  end

  # PATCH /posts/:id
  def update
    if @post.update(post_params)
      # ...
    end
  end

  private

  def post_params
    params.require(:post).permit(:title, :body)
  end
end
```

### Different params per action

Sometimes `create` and `update` accept different attributes, e.g. a slug that can only be set when the post is created. In that case, replace `post_params` with one method per action, named with a `_for_<action>` suffix: `post_params_for_create` and `post_params_for_update`. You MUST NOT keep a plain `post_params` next to them, or it isn't clear which one a new action uses.

The suffix keeps every params method for a resource starting with `post_params`, so they sit together and are easy to find.

Write out each list in full, even if some attributes repeat. You MUST NOT build one list from another. Then you can see exactly what each action accepts.

```ruby
class PostsController < ApplicationController
  # POST /posts
  def create
    @post = Post.new(post_params_for_create)
    # ...
  end

  # PATCH /posts/:id
  def update
    if @post.update(post_params_for_update)
      # ...
    end
  end

  private

  def post_params_for_create
    params.require(:post).permit(:title, :body, :slug)
  end

  def post_params_for_update
    params.require(:post).permit(:title, :body)
  end
end
```

### Unpermitted parameters

You SHOULD raise an error when a request sends a param the action doesn't permit, in every environment. This covers the attributes a Pundit policy permits too. By default, Rails drops the param and saves the rest. A client that sets a value then finds out later that it wasn't used. With the error, the response tells them straight away.

Set `config.action_controller.action_on_unpermitted_parameters = :raise` in `config/application.rb`. Rails has no status for `ActionController::UnpermittedParameters`, so it would respond with a 500. Map it to `:bad_request` (400) in the same file. A page then gets Rails' 400 page. An API renders its own error, as in [Rescuing errors](#rescuing-errors).

A form only sends the fields it renders. On a page, the error means the form has a field the controller doesn't permit, so the form's specs fail.

```ruby
# config/application.rb
config.action_controller.action_on_unpermitted_parameters = :raise
config.action_dispatch.rescue_responses["ActionController::UnpermittedParameters"] = :bad_request
```

## Authentication

Always use a gem or a built-in Rails authentication method to authenticate requests, e.g. `http_basic_authenticate_with`. You MUST NOT write a custom solution. Authentication is easy to get subtly wrong, and well-used code has already dealt with the edge cases.

Put the authentication check in `ApplicationController`, so every controller requires it by default. A new controller is then never left open by mistake. If a page needs to be public, skip the check in that controller with `skip_before_action`, and list only the actions that need it.

Use [Devise](../gems/devise/) for users who sign in. It is the default choice for any app with user accounts.

```ruby
class ApplicationController < ActionController::Base
  before_action :authenticate_user!
end
```

```ruby
class PostsController < ApplicationController
  skip_before_action :authenticate_user!,
    only: %i[index show]
end
```

An API that authenticates differently has its own root controller, one per root API namespace, named `ApiController`, e.g. `Api::V1::ApiController` in `app/controllers/api/v1/api_controller.rb`. It inherits from `ActionController::API`, not `ApplicationController`. Put the check in this controller, not in each API controller.

You MUST NOT name it `BaseController`. A `BaseController` belongs to a nested resource. It inherits from `ApplicationController` and adds to it, e.g. it loads the parent record. The root controller starts its own chain, so a different name shows that it does not. It also keeps lookups clear. Inside `Api::V1::Posts`, `BaseController` finds `Api::V1::Posts::BaseController`, while `ApiController` always finds the root.

When you use a built-in method, follow the Rails best practices for it:

- Keep usernames, passwords and tokens in Rails credentials or environment variables. You MUST NOT write them in the code.
- Compare secrets with `ActiveSupport::SecurityUtils.secure_compare`, not `==`. A plain comparison can leak the secret through timing attacks.
- Only accept credentials over HTTPS, e.g. with `config.force_ssl = true` in production.

```ruby
module Api
  module V1
    class ApiController < ActionController::API
      include ActionController::HttpAuthentication::Token::ControllerMethods

      before_action :authenticate

      private

      def authenticate
        authenticate_or_request_with_http_token do |token, _options|
          ActiveSupport::SecurityUtils.secure_compare(token, Rails.application.credentials.api_token)
        end
      end
    end
  end
end
```

```ruby
module Api
  module V1
    class PostsController < ApiController
    end
  end
end
```

See [Testing: Controllers and Routes](../../testing/controllers/#authentication) for the request specs.

## Rescuing errors

When you rescue an error with `rescue_from`, pass `with:` and the name of a private method. Start the name with `handle_`, then add the error class's name in snake case, e.g. `handle_record_not_found` for `ActiveRecord::RecordNotFound` and `handle_not_authorized_error` for `Pundit::NotAuthorizedError`. Keep the `Error` suffix, so the name says it handles a failure. You MUST NOT pass a block.

A named method is easy to find, and every handler starts the same way. A subclass can also override it to handle the error its own way, and call `super` for the default. You can't do that with a block.

```ruby
class ApplicationController < ActionController::Base
  rescue_from ActiveRecord::RecordNotFound,
    with: :handle_record_not_found

  private

  def handle_record_not_found
    # ...
  end
end
```

When a handler redirects, and a subclass or a controller that includes it might send the user somewhere else, redirect to the path from a private method. Name it after the handler, with `after_` in place of `handle_` and `_path` on the end, e.g. `after_not_authorized_error_path` for `handle_not_authorized_error`. The other controller then overrides the path, not the handler, and calls `super` for the default. The alert stays in one place, and the override only says where the user goes. See [Pundit: Unauthorised requests](../gems/pundit/#unauthorised-requests) for an example.

A handler that only one controller uses doesn't need a path method. Redirect in the handler.

Use `rescue_from` only for errors that aren't part of the app's normal flow, e.g. a record that isn't found, or a request the user isn't allowed to make. When an error is an outcome the app expects, handle it where the work is done, in a form or a job. Either one can recover from the error, or add the error. A form adds it to its errors and returns `false`, so the controller takes its normal failure path. A job adds it to the record it works on, e.g. it marks a subscription as failed when its payment fails. The action then shows every outcome the user can expect as a normal path, and its request spec covers each one.

An API renders its own response for each error a client can get, e.g. a record that isn't found, or a param the action doesn't permit. Rescue the error in the top-most controller that every API controller inherits from, e.g. `Api::V1::ApiController`, and render the same JSON shape as the API's other errors, e.g. `{ error: "Not found." }`. You MUST NOT leave an API's errors to Rails' default response. Rails picks its error page from the request's format, so a client that doesn't ask for JSON gets the HTML 404 page. The JSON Rails renders has its own shape, not the API's, so a client can't handle every error the same way.

```ruby
module Api
  module V1
    class ApiController < ActionController::API
      rescue_from ActiveRecord::RecordNotFound,
        with: :handle_record_not_found
      rescue_from ActionController::UnpermittedParameters,
        with: :handle_unpermitted_parameters

      # ...

      private

      def handle_record_not_found
        render json: { error: "Not found." }, status: :not_found
      end

      def handle_unpermitted_parameters(error)
        render json: { error: "Unpermitted parameters: #{error.params.join(", ")}." }, status: :bad_request
      end
    end
  end
end
```

See [Testing: Controllers and Routes](../../testing/controllers/#rescuing-errors) for the request specs.

```ruby
class NotifySubscribersJob < ApplicationJob
  # ...

  def perform(post)
    NewsletterClient.new.deliver(post.newsletter_id)
  rescue NewsletterClient::UnprocessableError
    post.update!(newsletter_status: :failed)
  end
end
```

### Other services failing

When a controller calls an [action](../actions/) that calls another service, the service can fail, e.g. it returns a 500 or times out. That isn't part of the app's normal flow. The user didn't cause it, and can't fix it by changing what they submitted. Give the action an error class for this cause, e.g. `Posts::SendNewsletter::ServiceError`, as in [Actions: Error handling](../actions/#error-handling). Rescue it with `rescue_from`, and name the handler after the action and the error, e.g. `handle_send_newsletter_service_error`. Errors the user or a developer caused, e.g. invalid data, still belong in a form, as above.

Always rescue the action's class for the service failing itself, e.g. `ServiceError`, even when you also rescue its subclasses. It is the catch-all: it covers every way the service can fail, including a cause added later. A subclass can have its own handler, e.g. when an API returns another status for a timeout, as below.

In the handler, redirect with an alert. Write the alert as fixed text, and you MUST NOT show the error's message. It might hold the other service's reply, or details about your systems.

```ruby
module Posts
  class NewslettersController < BaseController
    rescue_from Posts::SendNewsletter::ServiceError,
      with: :handle_send_newsletter_service_error

    # POST /posts/:post_id/newsletter
    def create
      # ...

      Posts::SendNewsletter.call(@post)

      redirect_to post_path(@post),
        notice: "Newsletter was sent."
    end

    private

    def handle_send_newsletter_service_error
      redirect_to post_path(@post),
        alert: "Newsletter could not be sent. Please try again later."
    end
  end
end
```

When the action [shares its errors](../actions/#shared-errors) with a group of actions, rescue the base class's error class for that cause, e.g. `Posts::NewsletterAction::ServiceError`, and name the handler after the base class. Put the base class's module first, e.g. `handle_posts_newsletter_action_service_error`. The base class is named after its group, not its task, so `NewsletterAction` alone doesn't say which records it works on. One handler then covers every action in the group.

```ruby
rescue_from Posts::NewsletterAction::ServiceError,
  with: :handle_posts_newsletter_action_service_error
```

When the module's name starts with the base class's name without `Action`, the full name says it twice, e.g. `handle_newsletter_subscribers_newsletter_action_service_error` for `NewsletterSubscribers::NewsletterAction`. Name the handler after the module alone instead, e.g. `handle_newsletter_subscribers_service_error`. The module's name still says which service failed. Use the full name in every other case, e.g. for `Posts::NewsletterAction`, because `handle_posts_service_error` doesn't say which service failed.

```ruby
rescue_from NewsletterSubscribers::NewsletterAction::ServiceError,
  with: :handle_newsletter_subscribers_service_error
```

Check each base class on its own. Another base class in the same module keeps its full name unless its own name starts the module's name, so the handlers' names don't clash. `NewsletterSubscribers::ImportAction` starts with "Import", not "Newsletter", so its handler is `handle_newsletter_subscribers_import_action_service_error`.

| Base class | Handler |
| --- | --- |
| `NewsletterSubscribers::NewsletterAction` | `handle_newsletter_subscribers_service_error` |
| `NewsletterSubscribers::ImportAction` | `handle_newsletter_subscribers_import_action_service_error` |

An API controller renders the error instead, with a 5xx status, so the client knows its request wasn't the problem. Render the action's class for the service failing with `:bad_gateway` (502), which says the other service failed.

When the client needs another status for one cause, give the action a subclass of that class for it, e.g. `Posts::SendNewsletter::TimeoutError`, and rescue it with its own handler. Use `:gateway_timeout` (504) when the service took too long to reply. Use `:service_unavailable` (503) when the service can't be reached for now, e.g. it is down for maintenance. A 503 tells the client to try again later.

Declare the subclass's `rescue_from` after the one for its parent class. Rails checks the handlers from the last one declared to the first, so the subclass's handler has to come last to be found first.

```ruby
rescue_from Posts::SendNewsletter::ServiceError,
  with: :handle_send_newsletter_service_error
rescue_from Posts::SendNewsletter::TimeoutError,
  with: :handle_send_newsletter_timeout_error

# ...

private

def handle_send_newsletter_service_error
  render json: { error: "Newsletter could not be sent. Please try again later." },
    status: :bad_gateway
end

def handle_send_newsletter_timeout_error
  render json: { error: "Newsletter could not be sent. Please try again later." },
    status: :gateway_timeout
end
```

When more than one controller calls actions in the group, and they all inherit from the same [`BaseController`](#nested-resources), put the `rescue_from` and its handler in the base controller, or in a concern the base controller includes. A post is sent as a public or a private newsletter from `Posts::PublicNewslettersController` and `Posts::PrivateNewslettersController`, and both inherit from `Posts::BaseController`. Each nested controller then gets the handler without an `include`, and the alert's text is in one place.

The handler is the base controller's own method, so it can read `@post`. `set_post` loads the post before the action runs, so redirect to the post in the handler. It needs no `after_` path method unless a nested controller sends the user somewhere else, as in [Rescuing errors](#rescuing-errors).

```ruby
module Posts
  class BaseController < ApplicationController
    before_action :set_post

    rescue_from Posts::NewsletterAction::ServiceError,
      with: :handle_posts_newsletter_action_service_error

    private

    def set_post
      # ...
    end

    def handle_posts_newsletter_action_service_error
      redirect_to post_path(@post),
        alert: "Newsletter could not be sent. Please try again later."
    end
  end
end
```

When the controllers that call the group's actions don't share a base controller, e.g. `PostsController` and `Posts::PrivateNewslettersController`, put the `rescue_from` and its handler in a concern instead, as in [Directory Layout: Concerns](../directory-layout/#concerns). Name it the same way as its handler, ending in `ErrorHandling`, e.g. `PostsNewsletterActionErrorHandling` in `app/controllers/concerns/posts_newsletter_action_error_handling.rb` for `handle_posts_newsletter_action_service_error`, or `NewsletterSubscribersErrorHandling` for `handle_newsletter_subscribers_service_error`. Include it in each controller that calls the group's actions. Every controller then handles the group's errors the same way, and the alert's text is in one place.

You MAY write the concern even when the controllers share a base controller, e.g. to keep the group's handlers in their own file. Include it once, in the base controller, e.g. `include PostsNewsletterActionErrorHandling` in `Posts::BaseController`, and override its `after_` path method there, e.g. `after_posts_newsletter_action_service_error_path` returning `post_path(@post)`. Each nested controller then gets the handler and the override without repeating them. When the base controller has nothing to override for the nested controllers, include the concern in each controller that calls the group's actions instead. See [Directory Layout: Concerns](../directory-layout/#concerns).

Like any shared concern, its handler can't read the controller's instance variables. Redirect to the path from a private method instead, as in [Rescuing errors](#rescuing-errors), e.g. `after_posts_newsletter_action_service_error_path`, and return `root_path` from it. Every user can see the root page, so the redirect always works.

```ruby
module PostsNewsletterActionErrorHandling
  extend ActiveSupport::Concern

  included do
    rescue_from Posts::NewsletterAction::ServiceError,
      with: :handle_posts_newsletter_action_service_error
  end

  private

  def handle_posts_newsletter_action_service_error
    redirect_to after_posts_newsletter_action_service_error_path,
      alert: "Newsletter could not be sent. Please try again later."
  end

  def after_posts_newsletter_action_service_error_path
    root_path
  end
end
```

The root page is only a fallback. A user sent there loses their place. Each controller SHOULD override the path method to go back to the record the user was working on, e.g. `post_path(@post)`. The override is the controller's own method, so it can read `@post`. The action raises after the controller has loaded it.

```ruby
class PostsController < ApplicationController
  include PostsNewsletterActionErrorHandling

  # ...

  private

  def after_posts_newsletter_action_service_error_path
    post_path(@post)
  end
end
```

For API controllers, write a separate concern that renders the fixed response with `:bad_gateway`, e.g. `Api::PostsNewsletterActionErrorHandling` in `app/controllers/concerns/api/posts_newsletter_action_error_handling.rb`. It needs no `after_` path method.

To report the error from the concern, see [Honeybadger: Error handling concerns](../gems/honeybadger/#error-handling-concerns).

See [Testing: Controllers and Routes](../../testing/controllers/#other-services-failing) for the request specs.

## Authorization

Use [Pundit](../gems/pundit/) to authorise requests. It is the default choice for any app with user accounts. The rules below apply whichever gem you use. See [Pundit: Controllers](../gems/pundit/#controllers) for how to write each check with Pundit.

Start every action with an authorisation check on its first line, before the action loads more data, changes a record or renders anything. Then the check is the first thing you read in each action, and no work happens for a user who isn't allowed to do it.

Leave a blank line after the check, so it stands apart from the rest of the action. If the check is the only line, there's nothing to separate.

```ruby
class PostsController < ApplicationController
  # PATCH /posts/:id
  def update
    authorize @post

    # ...
  end
end
```

Make every controller require the check by default, so a missing check fails in your specs rather than leaving the action open. Set this up once in `ApplicationController`, not in each controller. See [Pundit: Setup](../gems/pundit/#setup).

If an action really needs no check, opt out on the action's first line, not with a skip at the top of the controller. The opt-out then sits where the check would be, so anyone reading the action can see it was left out on purpose. A new action added to the controller still needs its own check.

## Routes

Rails works best with RESTful resources, so keep routes RESTful whenever you can. The sections above cover how to turn a custom action into a resource of its own.

### Only route the actions you have

Give every `resources` and `resource` call an `only:` list that matches the controller's actions. Then `rails routes` lists only routes that work, and no route points at a missing action. Use `only:`, not `except:`. A new action can't be reached until you add it to the list, just like a new attribute in strong parameters.

Leave `only:` off only when the controller has all seven standard actions.

```ruby
resources :posts, only: %i[index show]
```

### Use the routing helpers

Declare routes with `resources`, `resource`, `namespace` and `root`. You MUST NOT write paths by hand, e.g. `get "posts/:id/preview", to: "posts#preview"`. The helpers keep the URL, the controller and the path helper names in step.

When a controller does need a custom action, add it in a `member` or `collection` block.

```ruby
resources :posts, only: %i[show destroy] do
  member do
    post :duplicate
    get :preview
  end
end
```

### Singular resources

Use `resource`, not `resources`, when there is only one of something, e.g. a post's publication or the current user's profile. The route has no `:id`, and the controller is still named in the plural.

```ruby
resource :profile, only: %i[show edit update]
```

```ruby
class ProfilesController < ApplicationController
  # GET /profile
  def show
  end
end
```

### Namespaces

Use `namespace` when both the URL and the controller module change, e.g. an API or an admin area. Use `scope module:` when only the module changes, as with nested resources.

```ruby
namespace :api do
  namespace :v1 do
    resources :posts, only: %i[index show]
  end
end
```

```ruby
module Api
  module V1
    class PostsController < ApiController
      # GET /api/v1/posts
      def index
      end
    end
  end
end
```

### Shallow routes

Nest resources one level deep at most. You MUST NOT use `shallow: true`. A shallow member route has no `:post_id`, so `Posts::BaseController` can't load the post.

Instead, declare the actions that don't need the parent as a top-level resource of their own. Keep the actions that need the post, such as `index` and `create`, in `Posts::CommentsController`. Put the actions on a single comment in `CommentsController`.

```ruby
resources :posts do
  scope module: :posts do
    resources :comments, only: %i[index new create]
  end
end

resources :comments, only: %i[show edit update destroy]
```

```ruby
class CommentsController < ApplicationController
  # GET /comments/:id
  def show
  end

  # DELETE /comments/:id
  def destroy
  end
end
```

Each controller then loads its records the same way every time.

### Link with path helpers

Build links and redirects with path helpers or records, e.g. `post_path(@post)` or `redirect_to @post`. You MUST NOT write a URL as a string. If a route changes, the helper changes with it, and a helper that no longer exists raises an error instead of sending users to a dead page.

```ruby
redirect_to post_comments_path(@post)
```

## Testing

See [Testing: Controllers and Routes](../../testing/controllers/).

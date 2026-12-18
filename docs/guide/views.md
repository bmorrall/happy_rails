---
title: Views and Frontend
parent: The Guide
nav_order: 10
---

# Views and Frontend

How pages are rendered and made interactive.

## Templates and partials

Keep templates and partials simple. A template only outputs values and renders other parts of the page. It can use `if`, `elsif` and `else` to choose which section to show, and `each` to repeat a section for a list.

A value is different. A template can pick between two values with a simple `if` and `else`. When it needs more branches or more conditions, or has to format the value, move that into a component, a decorator or a helper.

Logic in a template can only be tested through a request spec, which is slow and checks the whole page. A component, decorator or helper has its own spec, so each case is quick to test on its own. The template then reads like the page it renders.

```erb
<%# app/views/posts/show.html.erb %>
<% if @post.published? %>
  <%= render "posts/comments", post: @post %>
<% elsif @post.submitted? %>
  <%= render "posts/review", post: @post %>
<% else %>
  <p>Comments open when the post is published.</p>
<% end %>
```

When a single value needs more branches, move them into a helper.

```erb
<%# app/views/posts/show.html.erb %>
<h1><%= @post.title %></h1>
<p><%= post_status(@post) %></p>
```

```ruby
module PostsHelper
  def post_status(post)
    if post.published?
      safe_join(["Published", date_tag(post.published_at)], " ")
    elsif post.submitted?
      "In review"
    else
      "Draft"
    end
  end
end
```

You MUST NOT write the same logic in the template.

```erb
<%# app/views/posts/show.html.erb %>
<h1><%= @post.title %></h1>
<p>
  <% if @post.published? %>
    Published <%= date_tag(@post.published_at) %>
  <% elsif @post.submitted? %>
    In review
  <% else %>
    Draft
  <% end %>
</p>
```

{: .rant }
> Simple templates also keep your options open. When a template only outputs values and renders other parts, you can move it to a simpler rendering engine later, without first pulling logic out of it.
>
> I've seen a template library that only lets a template call helpers, loop over a list and use a basic conditional. Nothing else. I like views to be that simple, even in ERB, which lets you write any Ruby you want. If a template couldn't be written in a library like that, it's doing too much.

When you render a partial, pass every value it uses as a named local, e.g. `post: @post`. You MUST NOT read an instance variable in a partial. The `render` call then shows everything the partial needs, and you can render it from any template, whatever instance variables that template has.

```erb
<%# app/views/posts/show.html.erb %>
<%= render "posts/byline", post: @post %>
```

```erb
<%# app/views/posts/_byline.html.erb %>
<p>By <%= post.author.name %></p>
```

You MUST NOT let the partial reach for `@post`.

```erb
<%# app/views/posts/show.html.erb %>
<%= render "posts/byline" %>
```

```erb
<%# app/views/posts/_byline.html.erb %>
<p>By <%= @post.author.name %></p>
```

You SHOULD NOT call a controller's helper method in a partial, e.g. `newsletter_stats_for(post)` from a `helper_method`. Call it in the template that renders the partial, and pass the value as a local. The partial then works on any page, not only on pages whose controller defines the helper method.

```erb
<%# app/views/posts/index.html.erb %>
<% @posts.each do |post| %>
  <%= render "posts/newsletter_stats", newsletter_stats: newsletter_stats_for(post) %>
<% end %>
```

Don't call it from inside a partial:

```erb
<%# app/views/posts/_post.html.erb %>
<%# Don't do this %>
<%= render "posts/newsletter_stats", newsletter_stats: newsletter_stats_for(post) %>
```

### Data attributes

Set data attributes with the `data:` option of a tag helper, e.g. `tag.div` or `content_tag`, or of another helper such as `link_to`. You MUST NOT write them as HTML in the template.

The helper turns each key into the attribute name, e.g. `turbo_frame:` into `data-turbo-frame`, and quotes and escapes each value. It turns a hash or an array into JSON, e.g. for a Stimulus value. Written by hand, you have to get each name, quote and `to_json` right yourself.

```erb
<%# app/views/posts/show.html.erb %>
<%= tag.div data: { controller: "comments", comments_url_value: post_comments_path(@post) } do %>
  <%= link_to "Show comments", post_comments_path(@post), data: { turbo_frame: "comments" } %>
<% end %>
```

You MUST NOT write the data attributes in the HTML.

```erb
<%# app/views/posts/show.html.erb %>
<div data-controller="comments" data-comments-url-value="<%= post_comments_path(@post) %>">
  <a href="<%= post_comments_path(@post) %>" data-turbo-frame="comments">Show comments</a>
</div>
```

## Helpers

Format primitive values with a helper, e.g. a date, a time or a boolean. Write one helper for each kind of value, and use it everywhere that value is shown: in templates, partials, other helpers, decorators and components. Every page then shows a date, or a yes or no, the same way, and you can change how they look in one place.

Avoid putting helpers in `ApplicationHelper`. Group related helpers in their own helper file. Name each file `<Things>Helper` after what it covers, in the plural, like the `PostsHelper` that Rails generates for a resource, e.g. `DatesHelper` for dates and times, and `BooleansHelper` for booleans. Each file then stays small, and its helper spec covers one kind of value. Rails includes every helper in `app/helpers` in every view, so you don't lose anything by splitting them up.

```ruby
# app/helpers/dates_helper.rb
module DatesHelper
  def date_tag(value)
    time_tag(value.to_date, l(value.to_date, format: :long))
  end

  def datetime_tag(value)
    time_tag(value, l(value, format: :long))
  end
end
```

```ruby
# app/helpers/booleans_helper.rb
module BooleansHelper
  def yes_no_tag(value)
    tag.span(value ? "Yes" : "No")
  end
end
```

```erb
<%# app/views/posts/show.html.erb %>
<p>Updated <%= datetime_tag(@post.updated_at) %></p>
<p>Featured: <%= yes_no_tag(@post.featured?) %></p>
```

You MUST NOT format the value in place, e.g. with `l` or `strftime`, even when it's only once.

```erb
<%# app/views/posts/show.html.erb %>
<p>Updated <%= @post.updated_at.strftime("%d/%m/%Y %H:%M") %></p>
<p>Featured: <%= @post.featured? ? "Yes" : "No" %></p>
```

A helper works from its arguments, Rails' own view helpers and the other helpers in `app/helpers`. Give a default as a value in the helper, or have the caller pass it in.

```ruby
# app/helpers/placeholders_helper.rb
module PlaceholdersHelper
  def placeholder_tag(text: "None")
    tag.span(text, class: "text-muted")
  end
end
```

You MUST NOT call a method that the code using the helper has to implement, e.g. a method each controller defines with `helper_method`, or one another module has to override. This includes the default of a keyword argument.

```ruby
# app/helpers/placeholders_helper.rb
# Don't do this
module PlaceholdersHelper
  def placeholder_tag(text: default_placeholder)
    tag.span(text, class: "text-muted")
  end
end
```

Rails includes every helper in every view, so the helper can be called where the method isn't defined, e.g. in a mailer view or another controller's page. It then raises `NameError`, and only when that line runs. The helper spec also has to define the method before it can call the helper, so the spec hides what the helper needs.

When a view needs a value from a [service for the app's own work](../services/#kinds-of-services), call the service in a helper, e.g. `markdown_tag` calls `MarkdownRenderer`. Templates, decorators and components then call the helper, not the service. Every page shows the value the same way, and the helper spec covers it.

You MUST NOT call a [service for another system](../services/#kinds-of-services) in a helper, e.g. `NewsletterClient`. The view would then decide when the request is made, and an error from the other service would stop the page halfway through rendering. Read the value in the controller instead. See [Controllers and Routes: Values from services](../controllers/#values-from-services).

```ruby
# app/helpers/markdown_helper.rb
module MarkdownHelper
  def markdown_tag(markdown)
    sanitize(MarkdownRenderer.new.render_html(markdown))
  end
end
```

```erb
<%# app/views/posts/show.html.erb %>
<%= markdown_tag(@post.body) %>
```

When a value isn't known, e.g. it's `nil`, strongly prefer to show it with an `unknown_value_tag` helper over a blank, a dash or "N/A" written in place. A helper or decorator that shows a value that can be `nil` then returns `unknown_value_tag` for it. Every page shows a missing value the same way, e.g. as a faded em dash. This isn't a hard rule: if your app already has its own way to show a missing value, keep using it. Give it an `aria-label`, so a screen reader says "Unknown" instead of reading out the dash.

```ruby
# app/helpers/unknown_values_helper.rb
module UnknownValuesHelper
  def unknown_value_tag
    tag.span("—", class: "text-muted", aria: { label: "Unknown" })
  end
end
```

Whether a section of the page shows is a business rule, e.g. a post that was never sent as a newsletter has no newsletter section. Ask a predicate named after the rule, e.g. `post.can_show_newsletter_stats?` on the post's decorator, or a method on the model if the app doesn't use decorators. See [Draper: Permissions](../gems/draper/#permissions). You SHOULD NOT check a value for `nil` in the template instead. The predicate names the rule, its spec covers it, and every page that shows the section asks the same question.

Inside a section that shows, a value can still be missing, e.g. a newsletter sent a minute ago has no stats yet. Pass the value to a helper, and let the helper choose what to show. The helper returns `unknown_value_tag` when there are no stats, and formats the open rate when there are. The template then only calls the helper, and the helper spec covers both cases.

```erb
<%# app/views/posts/show.html.erb %>
<% if post.can_show_newsletter_stats? %>
  <h2>Newsletter</h2>
  <p>Open rate: <%= newsletter_open_rate_tag(@newsletter_stats) %></p>
<% end %>
```

```ruby
# app/helpers/newsletters_helper.rb
module NewslettersHelper
  def newsletter_open_rate_tag(stats)
    return unknown_value_tag if stats.nil?

    number_to_percentage(stats.open_rate, precision: 1)
  end
end
```

Don't check for the value in the template:

```erb
<%# app/views/posts/show.html.erb %>
<%# Don't do this %>
<% if @newsletter_stats %>
  <h2>Newsletter</h2>
  <p>Open rate: <%= number_to_percentage(@newsletter_stats.open_rate, precision: 1) %></p>
<% end %>
```

## Forms

Prefer to build a form with `form_with`, and pass it a model or a form object as `model:`. `form_with` then works out the URL, the method and the param key from the model, fills each field with the model's value, and lets you show its errors. If the form needs its own attributes or validations, pass a form object instead of the model. See [Forms](../forms/).

If your app uses Simple Form, build forms with `simple_form_for` instead, in the same way. See [Simple Form](../gems/simple_form/).

```erb
<%# app/views/posts/new.html.erb %>
<%= form_with model: @post do |form| %>
  <%= form.label :title %>
  <%= form.text_field :title %>
  <%= form.submit %>
<% end %>
```

```erb
<%# app/views/posts/new.html.erb %>
<%= form_with model: @create_post_form do |form| %>
  <%# ... %>
<% end %>
```

Avoid `form_for` and `form_tag`, which `form_with` replaces. Avoid `form_with` with only a `url:` or a `scope:`, too. You then have to set the URL, the method and each field's value by hand.

```erb
<%# app/views/posts/new.html.erb %>
<%= form_with url: posts_path, scope: :post do |form| %>
  <%= form.label :title %>
  <%= form.text_field :title, value: @post.title %>
  <%= form.submit %>
<% end %>
```

### Fields the user can't set

A form MUST NOT offer a field the user can't set. The controller raises on an attribute the user isn't permitted to send, so the whole form fails with a 400. See [Controllers: Unpermitted parameters](../controllers/#unpermitted-parameters).

Guard each such field with a permission check. Leave the field out, or render it disabled, whichever suits the field. A disabled field still shows the value, and the browser doesn't send it. With Pundit, ask the form object through the form builder's `object`, e.g. `form.object.can_update_featured?`. The partial then works with whichever form object it's given, not one instance variable. Both `form_with` and Simple Form's builder have `object`. See [Pundit: Forms](../gems/pundit/#forms).

```erb
<%# app/views/posts/edit.html.erb %>
<%= form_with model: @update_post_form do |form| %>
  <%# ... %>

  <% if form.object.can_update_featured? %>
    <%= form.label :featured %>
    <%= form.check_box :featured %>
  <% end %>

  <%= form.submit %>
<% end %>
```

## Hotwire: Turbo and Stimulus

> **TODO:** Describe how you handle this.

## CSS and assets

You SHOULD NOT write the classes that style a theme element in a template or partial, e.g. a button, a badge or a panel. A layout that pages repeat is a theme element too, e.g. a grid of cards, or the spacing around each section of a page. Call a helper or a component that holds the classes instead, named with your theme's prefix, e.g. `theme_button`. See [Theme Elements](../../patterns/theme-elements/) for ways to build them.

Each element's classes are then written in one place. A change to the theme only changes the theme, not every page, and pages don't drift apart as some are updated and others are missed.

```erb
<%# app/views/posts/show.html.erb %>
<%= theme_button "Edit", edit_post_path(@post), variant: :secondary %>
```

Don't write the classes in place:

```erb
<%# app/views/posts/show.html.erb %>
<%# Don't do this %>
<%= link_to "Edit", edit_post_path(@post), class: "btn btn-outline-secondary" %>
```

You MAY write the classes for an element that only one template uses, e.g. a banner on the home page, the margin around one form, or the site header in the app's layout. Not every element needs a shared helper. It becomes a theme element when a second page needs it.

## Testing

See [Testing: Views and Frontend](../../testing/views/).

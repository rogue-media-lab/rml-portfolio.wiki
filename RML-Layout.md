**Rogue Media Lab - Layout**

The "*app/views/layout*" is very similar to React in that this is the main page that gets rendered when the app is built. The ruby *`<%= yield =>`* tag will show those pages created when called by the route.

I needed to show various views in the site as if they were there own sites. This meant they needed different headers and footers. I used a conditional to evaluate the controller in focus for these with this simple if statement:

```ruby
<main class="flex flex-col justify-center items-center min-h-screen">

  <%= render "shared/flash_notice" %>

  <% if controller_name == "blogs" %>
    <%= render "shared/blog_nav" %>
  <% elsif controller_name == "copywriter" %>
    <%= render "shared/copywriter_nav" %>
  <% elsif controller_name == "eastbounds" %>
    <%= render "shared/eastbound_nav" %>
  <% elsif controller_name == "hermit_plus" %>
    <%= render "shared/hermits_nav" %>
  <% end %>

  <%= yield %>
</main>
```

Every section of the site is wrapped in a main tag. I use that in some stimulus controllers to blur the main to focus on the menu. The flash messages are used my various controller actions to provide feed back. The if-else statements present the correct navbar for the specific project. The yield tag will show the generated content from the controller when hit by the route.
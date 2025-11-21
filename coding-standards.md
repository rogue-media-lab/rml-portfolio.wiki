  # Code Standards
  
  ## Controllers
  * Keep them Skinny: Controllers should be responsible for handling the request-response cycle. Their primary duties are:
       1. Authenticating and authorizing the user.
       2. Parsing request parameters.
       3. Passing data to and calling business logic in Models or Service Objects.
       4. Setting flash messages and rendering a view or redirecting.
   * Business logic should not live in the controller.

  ## Models (Active Record)
  * Models should contain logic directly related to the data they represent (e.g., validations, associations, simple calculations, and queries).
  * For business logic that is complex, involves multiple models, or interacts with external services, use a Service Object.
  
  ## Views & Frontend
  * Helpers: Use helper methods for simple, reusable view logic that generates small HTML snippets or formats data.
    * Example: The info_nav_link helper we created is a perfect use case for abstracting the common classes and structure of navigation links.
  * Partials: Use partials to keep views DRY, especially when iterating over a collection or extracting a significant, repeated block of HTML.
    * Example: The _project_card.html.erb partial we created is the conventional way to render items in a collection. Use render partial: "...", collection: @items for clean and efficient rendering.
  * Components (`ViewComponent`): For UI elements that are more complex than a simple partial and have their own presentation logic, use a component. Components encapsulate their own Ruby object and template.
    * Example: The existing PillComponent is a good example. Use components for things like modals, complex cards with state, or navigation bars.
  * CSS:
    * Utilize Tailwind CSS utility classes directly in the markup.
    * Avoid writing custom CSS files. If a component of styled elements is needed, consider creating a ViewComponent or a partial.
  * JavaScript:
    * Use Stimulus for client-side interactivity.
    * Keep JavaScript logic organized in controllers within app/javascript/controllers.
                                      
  ## Internationalization (I18n)
  * Do not hardcode user-facing strings (text, labels, messages) in views or controllers.                                             
   * Use the Rails I18n framework (t() helper) and store strings in the config/locales/ directory.

  ## Testing
  * All new features and bug fixes must be accompanied by tests.
  * Follow the existing testing structure in the test/ directory.
  * Use Minitest and system tests for integration and feature testing.
  
  ## Security
  * Run bundle exec brakeman periodically to scan for potential security vulnerabilities.
  * Always sanitize user input and be mindful of common web vulnerabilities (SQLi, XSS, CSRF). Use the built-in Rails protections for these.
  * Never commit secrets or credentials to the repository. Use Rails encrypted credentials.
  
  ## Git & Version Control
  * Branching: Create a new feature branch for every new feature or significant bug fix.
  * Commit Messages: Write clear, descriptive, and concise commit messages. A good commit message summarizes the what and why of the change.
  * Pull Requests: All code should be reviewed via a Pull Request before being merged into the main branch.

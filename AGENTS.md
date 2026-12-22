# Repository Guidelines

## Project Structure

XY.Rw contains HostedGPT, a Ruby on Rails chat application. Start in `app/models/` for relationships among conversations, assistants, and messages. Follow requests through `app/controllers/` to templates in `app/views/`. Keep compiled styles and source assets organized according to the existing layout in `app/assets/`. Place static files such as `public/logo_full_blue.jpg` in `public/`.

## Local Development

Follow the prerequisites in `README.md` and run commands from the repository root.

- `bin/dev` installs gems, prepares the database, and starts Rails, the Solid Queue worker, and the Tailwind watcher. Restart it after pulling dependency changes or migrations.
- `docker compose up --build` builds and starts the Docker development environment.
- `bundle exec rubocop` checks Ruby code against `.rubocop.yml`.

## Coding Style

Indent Ruby with two spaces. Use `snake_case` for methods and files and `CamelCase` for classes. For example, define `Conversation` in `app/models/conversation.rb`. Follow nearby tests for indentation because RuboCop excludes tests from its indentation width rule.

## Testing

Mirror the application structure under `test/` and name Minitest files `*_test.rb`. Describe observable behavior in each test name. For a change to conversation associations, add a case to `test/models/conversation_test.rb` and run `bin/rails test test/models/conversation_test.rb`.

Run `bin/rails test` for the regular suite and `bin/rails test:system` for browser tests. Docker users can run `docker compose run base rails test`. The documented Docker setup cannot run browser tests, so run those outside Docker.

## Commits and Pull Requests

Use a short imperative subject. Recent merged commits append the pull request number, as in `Localize Share Conversation dialog (#733)`.

Comment on the issue before starting work so contributors can coordinate. In the pull request, link the issue, explain the behavior change, and list tests run. Include screenshots when they help reviewers verify a visual change.

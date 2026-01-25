# Rails Stupid Coaching

A simple Rails application that simulates a "stupid coach" who gives blunt, motivational responses to your questions. Inspired by the classic "Stupid Coaching" concept, this app lets you ask anything and receive a grumpy reply to get you moving!

## Features
- Ask questions via a web form at `/ask`.
- Receive tailored responses:
  - If you say "I am going to work", the coach cheers you on.
  - Questions ending with "?" get a silly dismissal.
  - Everything else? A classic "I don't care, get dressed and go to work!" reply.
- Clean, Bootstrap-styled UI for a retro feel.
- System tests included to ensure the coach stays grumpy.

## Tech Stack
- **Ruby**: 3.3.5
- **Rails**: 7.1.3+
- **Database**: SQLite3
- **Frontend**: Bootstrap 5, Stimulus.js, Turbo
- **Testing**: Minitest with Capybara and Selenium

## Setup
1. Clone the repo and navigate to the directory.
2. Install dependencies: `bundle install`
3. Prepare the database: `bin/rails db:prepare`
4. Run the server: `bin/rails server`
5. Visit `http://localhost:3000/ask` to start coaching!

## Testing
Run the test suite: `bin/rails test`  
System tests use headless Chrome for browser simulation.

For more details, check the full Rails documentation or the app's config files. Enjoy your coaching session! 🚀

# ChronoBloom - Q72AZC5

![ChronoBloom Logo](https://raw.githubusercontent.com/your-username/chronobloom/main/docs/assets/logo.png) <!-- Placeholder for a logo -->

**Cultivate Your Time, Grow Your Knowledge. ChronoBloom empowers you to master your days, track your progress, and build a flourishing digital garden for your ideas.**

---

### Table of Contents
*   [🚀 About the Project](#-about-the-project)
    *   [The Vision Behind ChronoBloom](#the-vision-behind-chronobloom)
    *   [What is Q72AZC5?](#what-is-q72azc5)
    *   [Core Philosophy](#core-philosophy)
    *   [Technology Stack](#technology-stack)
*   [🌟 Key Features](#-key-features)
    *   [Integrated Dashboard](#integrated-dashboard)
    *   [Advanced Task Management](#advanced-task-management)
    *   [Habit & Goal Tracking](#habit--goal-tracking)
    *   [Digital Garden / Knowledge Base](#digital-garden--knowledge-base)
    *   [Journaling & Reflections](#journaling--reflections)
    *   [Time Blocking & Focus Sessions](#time-blocking--focus-sessions)
    *   [Analytics & Insights](#analytics--insights)
*   [⚙️ Technical Architecture & Design Choices](#️-technical-architecture--design-choices)
    *   [Backend (Ruby on Rails)](#backend-ruby-on-rails)
    *   [Frontend (StimulusJS & Tailwind CSS)](#frontend-stimulusjs--tailwind-css)
    *   [Database (PostgreSQL)](#database-postgresql)
    *   [Background Jobs (Sidekiq)](#background-jobs-sidekiq)
    *   [Testing](#testing)
    *   [Deployment Considerations](#deployment-considerations)
*   [🛠️ Installation & Setup](#️-installation--setup)
    *   [Prerequisites](#prerequisites)
    *   [Getting Started](#getting-started)
    *   [Environment Variables](#environment-variables)
    *   [Database Setup](#database-setup)
    *   [Running the Application](#running-the-application)
    *   [Running Tests](#running-tests)
*   [📖 Usage Guide](#-usage-guide)
    *   [Creating Your First Account](#creating-your-first-account)
    *   [Managing Tasks](#managing-tasks)
    *   [Cultivating Your Digital Garden](#cultivating-your-digital-garden)
    *   [Tracking Habits](#tracking-habits)
    *   [Utilizing Focus Sessions](#utilizing-focus-sessions)
*   [🤝 Contributing](#-contributing)
    *   [We Welcome Contributions!](#we-welcome-contributions)
    *   [How to Contribute](#how-to-contribute)
    *   [Development Environment Setup](#development-environment-setup)
    *   [Code Style & Linting](#code-style--linting)
    *   [Reporting Bugs & Suggesting Features](#reporting-bugs--suggesting-features)
    *   [Roadmap & Future Enhancements](#roadmap--future-enhancements)
*   [⚖️ License](#️-license)
*   [🙏 Acknowledgements](#-acknowledgements)
*   [📞 Contact](#-contact)

---

## 🚀 About the Project

In an increasingly distracting digital landscape, finding clarity, maintaining focus, and fostering continuous personal growth can be a significant challenge. **ChronoBloom - Q72AZC5** is a sophisticated, yet intuitive, web application meticulously crafted to address these modern-day dilemmas. It's more than just a productivity app; it's a personalized digital ecosystem designed to help you cultivate your time, manage your knowledge, and track your journey towards your most ambitious goals.

The name "ChronoBloom" encapsulates our core mission: "Chrono" (from the Greek `chronos`, meaning time) signifies our commitment to helping users master their time and manage their daily schedules effectively. "Bloom" represents the growth, development, and flourishing of ideas, habits, and personal potential that the platform aims to facilitate.

### The Vision Behind ChronoBloom

Our vision is to provide a holistic platform where users can seamlessly integrate their task management, habit tracking, knowledge organization, and personal reflections into a single, cohesive experience. We believe that by providing robust tools for these intertwined aspects of life, ChronoBloom can empower individuals to achieve greater productivity, deeper understanding, and a more fulfilling existence. It's about turning fragmented moments into meaningful progress and scattered thoughts into a coherent body of knowledge.

### What is Q72AZC5?

The "Q72AZC5" appended to ChronoBloom is an internal project code or identifier. It represents a specific iteration, solution architecture, or versioning tag for this particular deployment or development phase of the ChronoBloom project. While the core "ChronoBloom" vision remains constant, "Q72AZC5" denotes the unique set of features, architectural decisions, and specific implementation details that define this robust build, allowing for clear tracking and distinction in a multi-project or iterative development environment. Think of it as a unique serial number for *this* refined engine of personal growth.

### Core Philosophy

ChronoBloom is built on several key philosophies:
*   **Integrated Simplicity:** Powerful features don't have to be complex. We strive for a clean, intuitive interface that makes robust functionalities accessible.
*   **Empowerment Through Organization:** Giving users the tools to organize their tasks, thoughts, and habits empowers them to take control of their lives.
*   **Growth-Oriented:** Every feature is designed to support personal and professional development, from habit streaks to interconnected knowledge graphs.
*   **Data-Driven Insights:** Provide meaningful analytics to help users understand their patterns and optimize their time and efforts.
*   **Privacy & Ownership:** Your data is yours. We prioritize security and privacy, ensuring your personal growth journey remains personal.

### Technology Stack

ChronoBloom - Q72AZC5 is proudly built upon a modern, robust, and developer-friendly technology stack, ensuring scalability, maintainability, and a delightful user experience:

*   **Backend:** Ruby on Rails 7.x
    *   Leveraging the convention-over-configuration paradigm for rapid development and maintainability.
    *   RESTful API design for seamless frontend-backend communication.
    *   Active Record for efficient database interactions.
    *   Action Cable for potential real-time features (e.g., collaborative editing, live notifications).
*   **Frontend:**
    *   **StimulusJS:** A modest JavaScript framework by Basecamp, perfectly suited for enhancing static HTML with discreet, maintainable JavaScript behaviors. It's chosen for its lightweight nature and seamless integration with Rails.
    *   **Tailwind CSS:** A utility-first CSS framework that enables rapid UI development and highly customizable designs directly in your markup, ensuring a consistent and beautiful aesthetic.
    *   **Hotwire (Turbo, Stimulus):** Embracing the modern Rails approach for building fast, compelling user experiences without complex SPAs.
*   **Database:** PostgreSQL
    *   A powerful, open-source relational database known for its reliability, feature robustness, and performance, ideal for handling complex data relationships and ensuring data integrity.
*   **Background Processing:** Sidekiq (with Redis)
    *   For handling asynchronous tasks such as sending notifications, processing long-running reports, or periodic data maintenance without blocking the main application thread.
*   **Authentication:** Devise
    *   A flexible authentication solution for Rails, providing secure and comprehensive user management out of the box.
*   **Testing:** RSpec & Capybara
    *   Robust testing frameworks for ensuring code quality, functionality, and a bug-free experience.
*   **Asset Management:** Vite (via `jsbundling-rails` and `cssbundling-rails`)
    *   Modern and incredibly fast frontend tooling for bundling JavaScript and CSS assets.

## 🌟 Key Features

ChronoBloom - Q72AZC5 offers a comprehensive suite of features designed to cater to various aspects of personal productivity and knowledge management:

### Integrated Dashboard
A personalized command center offering a quick overview of your day.
*   **Today's Tasks:** See immediate priorities and upcoming deadlines.
*   **Habit Progress:** Track your daily streaks and overall habit health.
*   **Focus Session Status:** Quickly start or resume focus sessions.
*   **Recent Notes/Knowledge Snippets:** Access your most recent thoughts and ideas.
*   **Upcoming Events:** (Future Integration) Sync with external calendars.

### Advanced Task Management
Beyond simple to-do lists, ChronoBloom provides sophisticated task organization.
*   **Tasks & Subtasks:** Break down large goals into manageable steps.
*   **Prioritization:** Assign priority levels (High, Medium, Low) to focus your efforts.
*   **Due Dates & Reminders:** Set deadlines and receive timely notifications.
*   **Tags & Categories:** Organize tasks by project, context, or area of life.
*   **Recurring Tasks:** Set up daily, weekly, monthly, or custom recurring tasks.
*   **Smart Lists & Filters:** Create dynamic task views based on criteria (e.g., "Tasks Due This Week," "Work-Related High Priority").

### Habit & Goal Tracking
Cultivate positive routines and monitor your progress towards long-term objectives.
*   **Customizable Habits:** Define daily, weekly, or specific interval habits.
*   **Streak Tracking:** Visualize your consistency and build momentum.
*   **Goal Setting:** Link habits to larger goals, mapping out your journey.
*   **Progress Visualization:** Intuitive charts and graphs to show your habit health over time.
*   **Accountability Partner (Future):** Share habit progress with a trusted contact.

### Digital Garden / Knowledge Base
A personal wiki where your ideas can grow and interlink, fostering deeper understanding.
*   **Markdown Support:** Create rich, structured notes with full Markdown syntax.
*   **Bi-directional Linking:** Connect notes together (e.g., `[[Idea X]]`) to build a web of knowledge.
*   **Graph View (Future):** Visually explore the connections between your notes.
*   **Tags & Categories:** Organize your knowledge base for easy retrieval.
*   **Powerful Search:** Quickly find any note, idea, or concept within your garden.
*   **Rich Text Editor (Optional Toggle):** For users who prefer a more visual editing experience.
*   **Drafts & Version History:** (Future) Keep track of changes and restore previous versions.

### Journaling & Reflections
A private space for self-reflection and capturing daily thoughts.
*   **Private Entries:** Secure and personal journal entries.
*   **Prompt Library:** (Future) Access a library of prompts for guided reflection.
*   **Sentiment Analysis (Future):** Basic insights into your emotional patterns over time.
*   **Daily Review Templates:** Structured prompts for end-of-day or end-of-week reviews.

### Time Blocking & Focus Sessions
Dedicated tools to help you manage your time and maintain concentration.
*   **Pomodoro Timer:** Integrated timer for focused work intervals followed by short breaks.
*   **Session Logging:** Track how much time you spend on specific tasks or projects.
*   **Distraction Blocking (Future Integration):** Temporarily block distracting websites during focus sessions.
*   **Customizable Session Lengths:** Adjust work and break timers to your preference.

### Analytics & Insights
Understand your patterns and optimize your productivity.
*   **Productivity Reports:** Weekly and monthly summaries of completed tasks, habits, and focus time.
*   **Habit Health Score:** A quick gauge of your consistency.
*   **Time Distribution Charts:** See where your time is being spent across different categories.
*   **Goal Progress Tracking:** Visual indication of how close you are to achieving your goals.

## ⚙️ Technical Architecture & Design Choices

ChronoBloom - Q72AZC5 is engineered for performance, scalability, and maintainability, embracing modern Rails conventions and best practices.

### Backend (Ruby on Rails)
*   **Modular Design:** Leveraging Rails' MVC pattern, we maintain clear separation of concerns. Models encapsulate business logic and data persistence, views handle presentation, and controllers orchestrate interactions.
*   **RESTful APIs:** All interactions from the frontend to the backend adhere to RESTful principles, ensuring statelessness and a predictable interface.
*   **Active Record:** Provides an elegant ORM for interacting with the PostgreSQL database, reducing boilerplate code and enhancing development speed.
*   **Policy Objects:** For complex authorization logic, `Pundit` or custom policy objects are used to keep controllers thin and secure.
*   **Service Objects:** Business logic that doesn't fit neatly into a model or controller is encapsulated in service objects, promoting reusability and testability.

### Frontend (StimulusJS & Tailwind CSS)
*   **Hotwire First:** We prioritize server-rendered HTML and use Hotwire (Turbo and Stimulus) for interactivity. This approach minimizes JavaScript overhead, speeds up page loads, and simplifies development compared to single-page applications (SPAs).
    *   **Turbo:** Handles fast page navigation without full reloads, frame updates, and stream broadcasts for real-time partial updates.
    *   **StimulusJS:** Used for progressive enhancement. It's a "modest" JavaScript framework that adds behavior to HTML using data attributes, keeping JavaScript close to the HTML it enhances, making it easy to understand and maintain.
*   **Tailwind CSS:** Selected for its utility-first approach, allowing for highly customized and responsive designs directly in the HTML. This accelerates UI development and ensures consistency across the application without managing large CSS files.
*   **Vite for Assets:** Utilized for its lightning-fast development server and optimized build process for JavaScript and CSS assets, improving both developer experience and production performance.

### Database (PostgreSQL)
*   **Robustness & Scalability:** PostgreSQL is chosen for its advanced features, transactional integrity, and strong support for complex queries and large datasets, making it suitable for a growing application with diverse data needs.
*   **Data Modeling:** Relationships are carefully designed to support features like linked notes, nested tasks, and historical habit data efficiently. Indexes are strategically applied to optimize query performance.

### Background Jobs (Sidekiq)
*   **Asynchronous Processing:** Critical for tasks that are long-running or don't require immediate user feedback, such as sending email notifications, generating reports, or performing data cleanup. Sidekiq, backed by Redis, provides a reliable and performant solution for handling these jobs in the background, preventing the main web process from blocking.

### Testing
*   **Comprehensive Test Suite:**
    *   **RSpec:** For robust unit and integration testing of models, controllers, services, and policies.
    *   **Capybara with Feature Specs:** For end-to-end testing, simulating user interactions to ensure the application behaves as expected from a user's perspective.
    *   **FactoryBot:** Used for creating test data efficiently and consistently.
*   **CI/CD Integration:** Tests are integrated into a Continuous Integration pipeline (e.g., GitHub Actions, CircleCI) to automatically run on every push, ensuring code quality and preventing regressions.

### Deployment Considerations
*   **Containerization (Docker):** The application is designed with containerization in mind, providing a consistent environment across development, testing, and production.
*   **Cloud Agnostic:** Can be deployed on various cloud platforms like Heroku, AWS, DigitalOcean, or Render, leveraging their managed PostgreSQL and Redis services.
*   **Scalability:** The architecture supports horizontal scaling of web processes and Sidekiq workers to handle increased load.

## 🛠️ Installation & Setup

To get ChronoBloom - Q72AZC5 up and running on your local machine, follow these detailed steps.

### Prerequisites

Before you begin, ensure you have the following installed:

*   **Ruby:** Version 3.2.x or higher (check with `ruby -v`)
*   **Ruby on Rails:** Version 7.x (check with `rails -v`)
*   **PostgreSQL:** Version 14.x or higher (check with `psql --version`)
    *   Ensure PostgreSQL is running and you have a user with appropriate permissions.
*   **Node.js:** Version 18.x or higher (check with `node -v`)
*   **Yarn:** Version 1.x or higher (check with `yarn -v`)
*   **Redis:** Version 6.x or higher (for Sidekiq and Action Cable; check with `redis-cli ping` - should return PONG)
*   **Git:** For cloning the repository.

### Getting Started

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/chronobloom.git
    cd chronobloom
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript Dependencies:**
    ```bash
    yarn install
    # Or if using npm:
    # npm install
    ```

### Environment Variables

ChronoBloom uses environment variables for sensitive data and configuration.

1.  **Create `.env` file:**
    Copy the example environment file:
    ```bash
    cp .env.example .env
    ```

2.  **Edit `.env`:**
    Open the `.env` file and populate it with your specific values.
    *   `SECRET_KEY_BASE`: Generate a new key using `rails secret`.
    *   `DATABASE_URL`: Your PostgreSQL connection string (e.g., `postgresql://user:password@localhost:5432/chronobloom_development`). If running locally with default PostgreSQL setup, `database.yml` might suffice, but it's good practice to use env vars.
    *   `REDIS_URL`: Your Redis connection string (e.g., `redis://localhost:6379/1`).
    *   `MAILER_SENDER`: The email address ChronoBloom will use for sending emails (e.g., `no-reply@chronobloom.com`).
    *   `RAILS_MAX_THREADS`: (Optional) Adjust for performance, default is often 5.

    **Example `.env` (for local development):**
    ```
    SECRET_KEY_BASE=<your_generated_secret_key>
    RAILS_ENV=development
    DATABASE_URL=postgresql://localhost/chronobloom_development
    REDIS_URL=redis://localhost:6379/1
    MAILER_SENDER=notifications@chronobloom.local
    HOST=localhost:3000
    ```
    **Note:** For production, you will need to set these variables securely in your deployment environment.

### Database Setup

1.  **Create Databases:**
    ```bash
    rails db:create
    ```
    This will create `chronobloom_development` and `chronobloom_test` databases based on your `config/database.yml` and `.env` settings.

2.  **Run Migrations:**
    ```bash
    rails db:migrate
    ```
    This applies all pending database schema changes.

3.  **Seed Initial Data (Optional):**
    If you want some dummy data to play with immediately:
    ```bash
    rails db:seed
    ```
    *Check `db/seeds.rb` to see what data will be generated.*

### Running the Application

1.  **Start Redis Server:**
    Ensure your Redis server is running in a separate terminal or as a service.
    ```bash
    redis-server
    ```

2.  **Start Sidekiq (for background jobs):**
    In a new terminal window:
    ```bash
    bundle exec sidekiq
    ```

3.  **Start the Rails Server:**
    In another new terminal window:
    ```bash
    bin/dev
    ```
    `bin/dev` uses `foreman` or `heroku local` (if configured) to run the Rails server and the asset compilation (Vite) concurrently, providing a live-reloading development experience.

    If `bin/dev` is not set up or you prefer manual control, you can also run:
    ```bash
    rails server
    # And in another terminal for asset compilation (Vite):
    # yarn build --watch # or npm run build --watch
    ```

4.  **Access ChronoBloom:**
    Open your web browser and navigate to `http://localhost:3000`.

### Running Tests

It's highly recommended to run the test suite to ensure everything is working correctly after setup.

```bash
bundle exec rspec
```
For more detailed output or specific tests, refer to RSpec documentation.

## 📖 Usage Guide

Welcome to ChronoBloom! This section will give you a brief overview of how to get started and utilize its core features.

### Creating Your First Account
1.  **Navigate to the Sign Up page:** Once the application is running, go to `http://localhost:3000/users/sign_up`.
2.  **Register:** Fill in your email address, choose a strong password, and confirm it.
3.  **Login:** After successful registration, you'll be redirected to the login page or directly to your ChronoBloom dashboard.

### Managing Tasks
*   **Access Tasks:** From your dashboard or the main navigation, click on the "Tasks" link.
*   **Add a New Task:** Click the "Add New Task" button. Enter a clear description, set a priority, assign a due date, and optionally add tags or categories.
*   **Create Subtasks:** For larger tasks, you can add subtasks to break them down into smaller, actionable steps.
*   **Mark as Complete:** Click the checkbox next to a task to mark it as complete. Watch your progress grow!
*   **Filter & Sort:** Use the filtering and sorting options to view tasks by priority, due date, project, or status.

### Cultivating Your Digital Garden
*   **Access Notes:** Navigate to the "Knowledge Base" or "Digital Garden" section.
*   **Create a New Note:** Click "New Note." You can use Markdown for rich formatting.
*   **Link Notes:** Use the `[[Note Title]]` syntax to create internal links between your notes. As you type, ChronoBloom will suggest existing notes.
*   **Add Tags:** Categorize your notes with relevant tags to improve discoverability.
*   **Search:** Use the powerful search bar to quickly find any information across your entire knowledge base.

### Tracking Habits
*   **Go to Habits:** Select the "Habits" section from the navigation.
*   **Define a New Habit:** Click "Add New Habit." Give it a name (e.g., "Read 20 pages," "Meditate for 10 min"), specify its frequency (daily, weekly, specific days), and set a target.
*   **Check In:** Each day, mark your habits as completed to build streaks.
*   **Monitor Progress:** The habit tracker provides visual feedback on your consistency, motivating you to keep going.

### Utilizing Focus Sessions
*   **Start a Session:** From the dashboard or a dedicated "Focus" page, initiate a Pomodoro session.
*   **Work & Break:** The timer will guide you through focused work intervals and short breaks.
*   **Log Activity:** Optionally, link your focus session to a specific task or project to track your productive time.

Explore ChronoBloom's interface to discover all its capabilities. Contextual help and tooltips are integrated to guide you.

## 🤝 Contributing

We are thrilled you're considering contributing to ChronoBloom - Q72AZC5! Your help makes this project better for everyone. Whether it's reporting bugs, suggesting features, writing documentation, or submitting code, every contribution is valued.

### We Welcome Contributions!

*   **Feature Ideas:** Have a brilliant idea? Let us know!
*   **Bug Reports:** Found something broken? Please tell us!
*   **Code Contributions:** Want to add a new feature or fix a bug yourself? Fantastic!
*   **Documentation:** Clearer explanations or new guides are always appreciated.
*   **Design & UI/UX:** Improvements to the visual appeal or user experience.

### How to Contribute

1.  **Fork the Repository:** Start by forking the `chronobloom` repository to your GitHub account.
2.  **Clone Your Fork:** Clone your forked repository to your local machine.
    ```bash
    git clone https://github.com/your-username/chronobloom.git
    cd chronobloom
    ```
3.  **Create a New Branch:** Always create a new branch for your changes. This keeps the `main` branch clean.
    ```bash
    git checkout -b feature/your-feature-name-or-bugfix/issue-number
    # Example: git checkout -b feature/add-dark-mode
    # Example: git checkout -b bugfix/fix-task-sorting-issue-123
    ```
4.  **Make Your Changes:** Implement your feature, fix the bug, or update the documentation.
    *   **Follow Code Style:** Adhere to the existing code style. We use RuboCop for Ruby and ESLint for JavaScript.
    *   **Write Tests:** For new features or bug fixes, please add relevant tests (RSpec, Capybara) to ensure functionality and prevent regressions.
    *   **Update Documentation:** If your changes affect how ChronoBloom works or is set up, update the `README.md` or any relevant documentation files.
5.  **Commit Your Changes:** Write clear, concise commit messages. A good commit message explains *what* and *why* the change was made.
    ```bash
    git commit -m "feat: Add dark mode toggle to user settings"
    # Or "fix: Resolve issue where tasks disappear after sorting #123"
    ```
6.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-feature-name
    ```
7.  **Create a Pull Request (PR):**
    *   Go to your forked repository on GitHub.
    *   Click on the "Compare & pull request" button.
    *   Provide a detailed description of your changes in the PR template.
        *   **What problem does this solve?**
        *   **How was it solved?**
        *   **Any potential side effects?**
        *   **Screenshots/GIFs** (if applicable, especially for UI changes).
    *   Link to any relevant issues (e.g., `Closes #123`, `Fixes #456`).
    *   Request a review from the maintainers.

### Development Environment Setup

Ensure you have followed the [Installation & Setup](#️-installation--setup) steps. Beyond that:

*   **Linting:**
    *   Run RuboCop for Ruby code style checks: `bundle exec rubocop`
    *   Run ESLint for JavaScript code style checks: `yarn lint` (or `npm run lint`)
*   **Running Tests Continuously:**
    ```bash
    bundle exec guard
    ```
    This will run tests automatically when files change, speeding up your development loop.

### Code Style & Linting

We enforce a consistent code style to maintain readability and quality.

*   **Ruby:** We use RuboCop. Ensure your code passes `bundle exec rubocop`.
*   **JavaScript:** We use ESLint. Ensure your code passes `yarn lint`.

Please resolve any linting issues before submitting a Pull Request.

### Reporting Bugs & Suggesting Features

If you encounter a bug or have an idea for a new feature, please open an issue on the GitHub repository.

*   **For Bugs:**
    *   Provide a clear and concise description of the bug.
    *   Steps to reproduce the behavior.
    *   Expected behavior.
    *   Screenshots or error messages (if applicable).
    *   Your operating system, browser, Ruby/Rails versions.
*   **For Feature Requests:**
    *   Describe the feature you'd like to see.
    *   Explain the problem it solves or the benefit it provides.
    *   Provide any mockups or examples if possible.

### Roadmap & Future Enhancements

ChronoBloom - Q72AZC5 is a living project with ambitious goals. Here are some areas we're actively exploring or plan to implement:

*   **Mobile Application:** Native iOS/Android apps for on-the-go productivity.
*   **Advanced Analytics & Reporting:** Deeper insights into time usage, task completion rates, and knowledge growth patterns.
*   **AI-Powered Suggestions:** Smart task prioritization, habit nudges, and knowledge base connections.
*   **Calendar Integrations:** Sync with Google Calendar, Outlook Calendar, etc.
*   **External Service Integrations:** Connect with other productivity tools (e.g., GitHub, Slack, Notion).
*   **Team & Collaboration Features:** Shared tasks, notes, and projects for small teams.
*   **Dark Mode:** A soothing dark theme for late-night productivity sessions.
*   **Rich Text Editor (WYSIWYG):** An alternative to Markdown for note-taking.
*   **Public/Private Note Sharing:** Option to publish digital garden notes to a public URL.
*   **Gamification Elements:** More badges, rewards, and progression systems.

## ⚖️ License

ChronoBloom - Q72AZC5 is released under the MIT License. You are free to use, modify, and distribute this software, provided the original copyright and license notice are included.

See the `LICENSE` file for more details.

## 🙏 Acknowledgements

We extend our sincere gratitude to:

*   The entire Ruby on Rails community for creating and maintaining such an incredible framework.
*   The developers of PostgreSQL, Redis, StimulusJS, Tailwind CSS, Sidekiq, Devise, and all other open-source libraries that make ChronoBloom possible.
*   Our early testers and contributors for their invaluable feedback and support.
*   The broader open-source community, whose collaborative spirit inspires projects like ChronoBloom.

## 📞 Contact

Have questions, feedback, or just want to say hello?

*   **Project Maintainer:** [Your Name/Team Name]
*   **GitHub Issues:** [https://github.com/your-username/chronobloom/issues](https://github.com/your-username/chronobloom/issues)
*   **Email:** [contact@chronobloom.com](mailto:contact@chronobloom.com) (or your preferred contact email)

---

**Master Your Time. Grow Your Future. With ChronoBloom.**
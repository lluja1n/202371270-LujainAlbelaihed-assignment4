# Technical Documentation — Assignment 4

## 1. Project Overview

This project is a responsive and interactive personal portfolio website developed using HTML, CSS, and JavaScript.

Assignment 4 extends the previous assignments by improving the layout, responsiveness, and accessibility, adding an interactive Terminal Mode, and deploying the website using GitHub Pages.

The website is implemented using vanilla JavaScript without external frameworks.

## 2. HTML Structure

The website uses semantic HTML elements to organize its content.

### Header and Navigation

The header contains my name, a short description, navigation links, a theme toggle button, and a Terminal Mode button.

The navigation includes links to About Me, Skills, Projects, GitHub Repositories, and Contact.

### About Me

The About Me section contains a short introduction and personal tagline.

### Skills

The Skills section displays programming languages using an unordered list.

### Projects

The Projects section contains three projects:

1. Smart Mailbox
2. Digital Traffic Light System
3. E-Waste Management System

Each project includes a title, image, and description.

Project cards contain `data-category` attributes used for filtering.

### GitHub Repositories

The GitHub section dynamically displays public repositories retrieved from the GitHub REST API.

### Contact

The Contact section contains a form with Name, Email, and Message fields.

A feedback element displays validation messages after submission.

### Terminal Mode

The terminal interface is implemented as an overlay containing a terminal header, output area, and command input form.

The terminal remains hidden until the user opens it.

## 3. CSS Styling

CSS is stored in `css/styles.css`.

The website uses a pink, dusty mauve, and sage green color palette.

Flexbox is used to organize project cards, skills, navigation, and form elements. CSS Grid is used for GitHub repository cards.

Separate CSS rules define light and dark modes.

### Project and GitHub Cards

Project cards use consistent spacing and a column layout.

GitHub repository cards use a column layout to keep their repository links aligned.

### Terminal Design

The terminal uses a dark background, monospace font, green command prompt, and a styled header.

The terminal overlay is centered on the screen.

The command input has a transparent background without a visible border or rounded box, making it resemble a command-line interface.

### Smooth Transitions

CSS transitions are applied to the page background, text, header, project cards, buttons, and form elements.

The `scroll-behavior: smooth` property provides smooth navigation between sections.

## 4. Responsive Design

The website uses CSS media queries to adjust its layout on smaller screens.

On smaller screens:

- Navigation links are displayed vertically.
- Project cards use the available width.
- GitHub repository cards are displayed in a single column.
- Spacing and padding are adjusted.
- The terminal overlay and input layout adapt to smaller screens.

## 5. JavaScript Features

JavaScript is stored in `js/script.js`.

### 5.1 Dark and Light Mode

An event listener detects clicks on the theme toggle button.

JavaScript adds or removes the `dark-mode` class from the body element.

The icon switches between the moon and sun symbols depending on the active theme.

### 5.2 State Management

The website uses `localStorage` to save user preferences.

Stored values include:

| Key | Purpose |
|---|---|
| `theme` | Saves the light or dark theme |
| `projectFilter` | Saves the selected project category |
| `projectSort` | Saves the selected sorting order |

When the page loads, JavaScript retrieves the saved values and restores the preferences.

### 5.3 Back to Top Button

The Back to Top button appears when the user scrolls more than 300 pixels down the page.

Clicking the button smoothly scrolls to the top.

### 5.4 Project Filtering and Sorting

The Projects section includes three filter buttons:

- All
- Hardware
- Software

JavaScript compares the selected filter with each project's `data-category` attribute.

Sorting is implemented using `sort()` and `localeCompare()`.

The available sorting options are Default Order, A–Z, and Z–A.

Both features are handled through the `updateProjects()` function.

The selected filter is highlighted using the `active` CSS class.

### 5.5 GitHub API Integration

The website retrieves public repositories using:

`https://api.github.com/users/lluja1n/repos?sort=updated&per_page=6`

The implementation uses:

- `fetch()` to send an HTTP request.
- `async/await` for asynchronous operations.
- `response.ok` to check the response.
- `response.json()` to process JSON data.
- DOM methods to create repository cards.
- `DocumentFragment` to prepare cards before insertion.

Each repository card displays a name, description, and link.

### 5.6 Contact Form Validation

The contact form uses JavaScript to validate user input before accepting a demonstration submission.

Validation includes:

- Checking that all fields are completed.
- Checking the email input's format.
- Rejecting email addresses containing spaces.

If validation fails, an error message is displayed.

If validation succeeds, a success message is displayed, and the form fields are cleared.

The form does not send data to a backend server.

### 5.7 Interactive Terminal Mode

Terminal Mode allows visitors to explore the portfolio using simulated command-line commands.

The terminal is opened using the `>_` button in the header.

JavaScript controls opening, closing, command processing, and displaying responses.

**Supported commands:**

| Command | Function |
|---|---|
| `help` | Displays available commands |
| `about` | Displays my introduction |
| `ls` | Lists portfolio sections |
| `ls projects` | Lists my three projects |
| `ls skills` | Displays programming skills |
| `github` | Displays my GitHub profile URL |
| `contact` | Displays contact instructions |
| `clear` | Clears terminal output |
| `exit` | Closes the terminal |

#### Command Processing

When the user submits a command:

1. JavaScript prevents the form from refreshing the page.
2. The entered command is trimmed and converted to lowercase.
3. The command is compared with the supported commands.
4. A corresponding response is displayed.
5. The input field is cleared.

Unknown commands display an error message suggesting the `help` command.

The `printTerminal()` function creates output elements dynamically using JavaScript.

#### Terminal Interactions

The terminal supports:

- Opening through the Terminal Mode button.
- Closing through the close button.
- Closing by pressing Escape.
- Closing by clicking outside the terminal window.
- Keyboard focus management.
- Clearing terminal output.
- Displaying error messages for unsupported commands.

The terminal is simulated locally and does not execute real system commands.

## 6. Performance Optimization

The application includes the following improvements:

### Lazy Loading

Project images use `loading="lazy"` to defer loading until needed.

### Asynchronous Image Decoding

Images use `decoding="async"`.

### Deferred JavaScript

The JavaScript file uses the `defer` attribute.

### Efficient DOM Rendering

A `DocumentFragment` is used when generating GitHub repository cards.

### Reduced Motion

The website uses a `prefers-reduced-motion` media query to reduce animations for users who prefer less motion.

A previous Lighthouse mobile performance test returned a score of 100.

## 7. Accessibility Improvements

Accessibility features include:

- Semantic HTML elements.
- Accessible labels for buttons.
- Visible keyboard focus indicators.
- Feedback messages using `aria-live`.
- Keyboard interaction support in Terminal Mode.
- Focus restoration when the terminal closes.
- Reduced-motion support.

## 8. Deployment

The website is deployed using GitHub Pages.

The deployment uses the public Assignment 4 repository and its `main` branch.

**Live website:**

https://lluja1n.github.io/202371270-LujainAlbelaihed-assignment4/

The website can also run locally using Visual Studio Code and Live Server.

## 9. Error Handling and User Feedback

The website provides feedback for different situations.

### Contact Form

Invalid input displays an error message explaining what needs to be corrected.

### GitHub API

The GitHub section displays loading, empty-result, and error messages.

### Terminal Mode

Unsupported commands display a command-not-found message and suggest using `help`.

## 10. Testing

The following test cases can be used to verify the final website:

| Feature | Test | Expected Result |
|---|---|---|
| Navigation | Click a navigation link | Page moves to the correct section |
| Filtering | Select Software | Matching projects appear |
| Sorting | Select A–Z | Projects appear alphabetically |
| Combined Logic | Filter and sort | Both selections are applied |
| State Persistence | Refresh the website | Saved preferences are restored |
| Theme Toggle | Click the moon/sun button | Theme and icon change |
| GitHub API | Load the GitHub section | Public repositories appear |
| API Error Handling | Simulate request failure | Error message appears |
| Contact Form | Submit invalid input | Validation error appears |
| Terminal Mode | Click the terminal icon | Terminal overlay opens |
| Terminal Commands | Enter `ls projects` | Three projects are listed |
| Terminal Error Handling | Enter an unknown command | Command-not-found message appears |
| Terminal Exit | Enter `exit` | Terminal closes |
| Keyboard Interaction | Press Escape | Terminal closes |
| Responsive Layout | Test smaller screens | Content fits the screen |
| Deployment | Open GitHub Pages URL | Website loads online |

These are expected results. Final submission should only report tests as passed after they have been performed.

## 11. Limitations

- The contact form does not send messages to a server.
- Only public GitHub repositories are retrieved.
- GitHub API requests depend on network availability and API rate limits.
- User preferences are stored locally in the browser.
- Terminal commands are simulated and cannot execute real operating system commands.

## 12. Conclusion

Assignment 4 combines the features developed throughout the course into a deployed personal portfolio website.

The final application demonstrates responsive web design, external API integration, state management, advanced JavaScript logic, accessibility improvements, and interactive Terminal Mode functionality.

# GitHub User Profile Fetcher

This is a single-page web application built with vanilla HTML, CSS, and JavaScript, leveraging the Bootstrap framework for a responsive and professional design. It allows users to fetch and display the account creation date of any public GitHub user.

## Features

*   **GitHub User Lookup:** Enter a GitHub username to retrieve their account creation date.
*   **Account Creation Date Display:** Shows the user's `created_at` date in `YYYY-MM-DD UTC` format.
*   **Optional Authentication:** Supports fetching data with a GitHub Personal Access Token for higher API rate limits.
*   **Loading States:** Provides visual feedback while data is being fetched.
*   **Error Handling:** Displays user-friendly messages for invalid usernames, API rate limits, or network issues.
*   **Responsive Design:** Built with Bootstrap for a great experience on various screen sizes.
*   **Client-Side Only:** No server-side components required; runs entirely in the browser.

## Technologies Used

*   **HTML5:** For the page structure.
*   **CSS3:** Custom styles for minor adjustments.
*   **JavaScript (Vanilla ES6+):** For all client-side logic, including API calls and DOM manipulation.
*   **Bootstrap 5.3:** For responsive layout, styling, and UI components, loaded via CDN.

## Setup and Usage

This application is designed to run directly in your web browser.

1.  **Clone the repository (or save the `index.html` file):**
    ```bash
    git clone https://github.com/your-username/github-user-fetcher.git
    cd github-user-fetcher
    ```
    (Note: If this were a real repo, you'd replace `your-username` with the actual one.)

2.  **Open `index.html`:**
    Simply open the `index.html` file in your preferred web browser.

3.  **Enter a GitHub Username:**
    In the input field labeled "GitHub Username", type the username of the GitHub account you wish to query (e.g., `octocat`, `google`).

4.  **Fetch Account Details:**
    Click the "Fetch Account Details" button. The application will then display the account creation date below the form.

### Using a GitHub Personal Access Token (Optional)

To avoid GitHub API rate limits (especially for frequent use or testing), you can provide a Personal Access Token (PAT) by appending it to the URL as a query parameter.

1.  **Generate a PAT:**
    *   Go to your GitHub settings.
    *   Navigate to "Developer settings" > "Personal access tokens" > "Tokens (classic)".
    *   Click "Generate new token" and give it a descriptive name.
    *   No specific scopes are needed for public user data, but if you encounter issues, `public_repo` or `read:user` might be considered.
    *   **CRITICAL:** Copy your token immediately after creation, as it will not be shown again.

2.  **Append Token to URL:**
    Open `index.html` in your browser, then add `?token=YOUR_GITHUB_TOKEN_HERE` to the URL in the address bar.
    **Example:** `file:///path/to/your/index.html?token=ghp_YOUR_ACTUAL_TOKEN`
    (Replace `YOUR_GITHUB_TOKEN_HERE` with your actual token).

    The application will automatically detect and use this token for authenticated requests.

## Error Handling

*   **User Not Found:** If a username does not exist, an appropriate error message will be displayed.
*   **API Rate Limit:** If you hit GitHub's API rate limit, a message will inform you, suggesting the use of a Personal Access Token.
*   **Network Issues:** Any network-related errors during the fetch request will also be reported.

## Project Structure

```
.
├── index.html
├── README.md
└── LICENSE
```

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
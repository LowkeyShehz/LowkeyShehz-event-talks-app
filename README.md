# LowkeyShehz-event-talks-app

This is a simple, single-page web application for a 1-day event filled with technical talks. It displays a schedule of 6 talks, each 1 hour long, with 10-minute transitions between them. A 1-hour lunch break is included after the third talk. Users can search for talks based on their categories.

## Features

*   **Dynamic Schedule:** Displays the full day's schedule with calculated timings.
*   **Talk Details:** Each talk includes a title, speaker(s), categories, and a description.
*   **Search by Category:** Users can filter talks by entering keywords related to their categories.
*   **Single HTML File:** The entire application (HTML, CSS, JavaScript, and data) is self-contained within a single `index.html` file, making it serverless and easy to deploy.

## Technologies Used

*   HTML
*   CSS
*   JavaScript

## How to Run Locally

To run this application locally, you only need a web browser and a simple HTTP server.

1.  **Save the `index.html` file:** Ensure you have the `index.html` file in a directory on your local machine.
2.  **Open a terminal or command prompt** and navigate to the directory where `index.html` is located.
3.  **Start a simple Python HTTP server:**
    If you have Python installed, you can use its built-in HTTP server:
    ```bash
    python3 -m http.server
    ```
    (If `python3` is not found, try `python -m http.server`)
4.  **Access the application:**
    Open your web browser and go to `http://localhost:8000/`.

You should now see the event schedule. Use the search bar at the top to filter talks by category (e.g., "AI", "JavaScript", "Cloud", "Security", "Data Science", "Node.js").

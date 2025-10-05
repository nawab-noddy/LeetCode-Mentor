# LeetCode Mentor ✨

An AI-powered Chrome Extension built to provide a seamless, distraction-free DSA practice experience directly on the LeetCode website.

## The Problem
Practicing on LeetCode often involves switching tabs to get hints, understand solutions, or analyze complexity. This constant context-switching breaks focus and reduces productivity.

## The Solution
LeetCode Mentor is an in-page chatbot that understands which problem you are on and provides focused help with just one click. To minimize distraction, it offers only three essential features:
- **AI-Powered Hint:** Get a gentle nudge in the right direction.
- **Optimal Solution:** Study a well-commented solution after you've tried your best.
- **Time & Space Complexity:** Understand the efficiency of the solution.

![LeetCode Mentor Screenshot](<INSERT_YOUR_SCREENSHOT_URL_HERE>)
*(Suggestion: Take a new, clean screenshot of your finished UI and upload it to your GitHub repository, then replace the text above with its link.)*

## Features
- **Draggable & Resizable UI:** Adjust the chatbot's position and size to your liking.
- **Typewriter Effect:** Watch the AI's response unfold in real-time.
- **Copy Code Button:** Instantly copy the provided solution to your clipboard.
- **Minimalist Design:** A clean, focused interface to keep you in the zone.

## Tech Stack
- **Backend:** Java, Spring Boot, REST API
- **AI:** Google Gemini API
- **Frontend:** Chrome Extension (JavaScript, HTML, CSS)

---
## Setup and Installation Guide

Follow these steps to get LeetCode Mentor running on your local machine.

### 1. Backend Setup (Spring Boot Server)
The backend is responsible for communicating with the Gemini AI.

**Prerequisites:**
- Java 21 or later
- Apache Maven

**Steps:**
1.  Clone this repository:
    ```bash
    git clone [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)
    ```
2.  Navigate to the backend directory:
    ```bash
    cd leetcode-mentor/mentor
    ```
3.  Add your Google Gemini API key:
    - Open the file `src/main/resources/application.properties`.
    - Replace the placeholder `YOUR_GEMINI_API_KEY` with your actual key:
      ```properties
      gemini.api.key=YOUR_GEMINI_API_KEY
      ```
4.  Run the server:
    ```bash
    mvn spring-boot:run
    ```
    The server will start on `http://localhost:8080`.

### 2. Frontend Setup (Chrome Extension)
The frontend is the chatbot UI that appears on LeetCode.

**Steps:**
1.  Open Google Chrome and navigate to `chrome://extensions`.
2.  Enable **"Developer mode"** using the toggle in the top-right corner.
3.  Click the **"Load unpacked"** button.
4.  A file dialog will open. Select the main `leetcode-mentor` folder (the one that contains `manifest.json`).
5.  The "LeetCode Mentor" extension will now appear in your list of extensions and will be active.

## How to Use
1.  Make sure your backend server is running.
2.  Open any problem on the LeetCode website (e.g., `https://leetcode.com/problems/two-sum/`).
3.  The LeetCode Mentor chatbot will automatically appear on the page. Enjoy your focused practice session!
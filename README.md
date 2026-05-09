# Static HTML Server

This project sets up a simple static HTML server to serve web pages and static assets using Node.js and Express.

## Project Structure

```
static-html-server
├── public
│   ├── index.html          # Main HTML document
│   ├── 12.jqueryAjaxCall.html # Example of jQuery AJAX calls
│   ├── css
│   │   └── styles.css      # CSS styles for the application
│   ├── js
│   │   └── main.js         # JavaScript for interactivity
│   └── data
│       └── data.txt        # Sample data for AJAX requests
├── server.js               # Main server script
├── package.json            # npm configuration file
└── README.md               # Project documentation
```

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm (Node Package Manager)

### Installation

1. Clone the repository:

   ```
   git clone <repository-url>
   cd static-html-server
   ```

2. Install the dependencies:

   ```
   npm install
   ```

### Running the Server

To start the server, run the following command:

```
node server.js
```

The server will start and listen on the specified port (default is 3000). You can access the application by navigating to `http://localhost:3000` in your web browser.

### File Descriptions

- **public/index.html**: The entry point of the web application.
- **public/12.jqueryAjaxCall.html**: Demonstrates how to use jQuery for AJAX calls.
- **public/css/styles.css**: Contains styles for the application.
- **public/js/main.js**: JavaScript code for adding interactivity.
- **public/data/data.txt**: Sample data used for AJAX requests.
- **server.js**: Sets up the HTTP server to serve static files.
- **package.json**: Lists project dependencies and scripts.

### License

This project is licensed under the MIT License. See the LICENSE file for details.
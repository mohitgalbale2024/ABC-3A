# Node.js Static Website

This project is a simple Node.js application that serves a static website. It includes an HTML file, CSS for styling, and JavaScript for client-side interactivity.

## Project Structure

```
node-static-website
├── public
│   ├── index.html       # Main HTML document
│   ├── styles.css       # Styles for the website
│   └── script.js        # Client-side JavaScript
├── src
│   └── server.js        # Node.js server to serve static files
├── package.json         # npm configuration file
├── .gitignore           # Files and directories to ignore by Git
└── README.md            # Project documentation
```

## Getting Started

### Prerequisites

- Node.js installed on your machine.

### Installation

1. Clone the repository:
   ```
   git clone <repository-url>
   cd node-static-website
   ```

2. Install the dependencies:
   ```
   npm install
   ```

### Running the Application

To start the server, run the following command:
```
node src/server.js
```

The static website will be available at `http://localhost:3000`.

### Usage

- Open your web browser and navigate to `http://localhost:3000` to view the static website.

### License

This project is licensed under the MIT License.
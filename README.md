# TODO List

A simple TODO list web application built with Node.js, Express, and EJS.

## Features

- Add new tasks
- Delete tasks
- Clean and simple interface

## Technologies

- **Node.js** - Runtime environment
- **Express** - Web framework
- **EJS** - Templating engine
- **Body-Parser** - Parse form data

## Installation

1. Clone the repository:
```bash
git clone <your-repository-url>
cd TODO_list
```

2. Install dependencies:
```bash
npm install
```

3. Run the application:
```bash
node server.js
```

4. Open your browser and navigate to:
```
http://localhost:3000
```

## Usage

- Enter a task in the input field and click "Add" to create a new task
- Click "Delete" next to any task to remove it from the list

## Project Structure

```
TODO_list/
├── public/
│   └── styles.css      # Styling
├── views/
│   └── index.ejs       # Main template
├── server.js           # Express server
├── package.json        # Dependencies
└── README.md           # Documentation
```

## License

ISC

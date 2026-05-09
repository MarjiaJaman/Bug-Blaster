# 🐛 Bug Blaster

A modern, intuitive bug tracking application built with React. Manage and prioritize software bugs with a beautiful, user-friendly interface.

![Bug Blaster](https://img.shields.io/badge/React-18.x-61DAFB?style=flat-square&logo=react)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript)
![CSS3](https://img.shields.io/badge/CSS3-Styled-1572B6?style=flat-square&logo=css3)

## ✨ Features

- **Create & Manage Tickets** - Add bug tickets with title, description, and priority level
- **Priority Levels** - Categorize bugs as Low, Medium, or High priority
- **Visual Priority Indicators** - Color-coded dots and borders for quick identification
- **Edit Tickets** - Update existing tickets with ease
- **Delete Tickets** - Remove resolved or duplicate bug reports
- **Smart Sorting** - Sort tickets by priority (High to Low or Low to High)
- **Modern UI** - Beautiful ocean-themed gradient design with smooth animations
- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices

## 🚀 Getting Started

### Installation

```bash
git clone https://github.com/yourusername/bug-blaster.git
cd bug-blaster
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 📖 Usage

**Create a Ticket:** Fill in the title, description, select priority, and click Submit.

**Edit a Ticket:** Click Edit on any ticket, modify details, and click Submit.

**Sort Tickets:** Use the dropdown to sort by priority (High to Low or Low to High).

**Delete a Ticket:** Click Delete to remove a ticket permanently.

## 🛠️ Built With

- React with Hooks (useState, useEffect, useReducer)
- CSS3 with gradients and animations
- Create React App

## 📁 Project Structure

```
bug-blaster/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── TicketForm.js      # Form for creating/editing tickets
│   │   ├── TicketItem.js      # Individual ticket display
│   │   └── TicketList.js      # List of all tickets
│   ├── reducers/
│   │   └── ticketReducer.js   # State management logic
│   ├── utilities/
│   │   └── sortingUtilities.js # Sorting functions
│   ├── App.js                 # Main application component
│   ├── App.css                # App-level styles
│   ├── styles.css             # Global styles and theme
│   └── index.js               # Application entry point
├── package.json
└── README.md
```

## 🎯 Key Components

### TicketReducer

Manages application state using React's useReducer hook:

- `ADD_TICKET` - Create new ticket
- `UPDATE_TICKET` - Modify existing ticket
- `DELETE_TICKET` - Remove ticket
- `SET_EDITING_TICKET` - Set ticket for editing
- `CLEAR_EDITING_TICKET` - Clear editing state
- `SET_SORTING` - Update sort preference

### Sorting Utilities

Smart sorting functions that organize tickets by priority level, ensuring bugs are addressed in the right order.

## 🔧 Available Scripts

### `npm start`

Runs the app in development mode at [http://localhost:3000](http://localhost:3000)

### `npm test`

Launches the test runner in interactive watch mode

src/
├── components/
│ ├── TicketForm.js # Form for creating/editing tickets
│ ├── TicketItem.js # Individual ticket display
│ └── TicketList.js # List of all tickets
├── reducers/
│ └── ticketReducer.js # State management logic
├── utilities/
│ └── sortingUtilities.js # Sorting functions
├── App.js # Main component
└── styles.css # Global styles

```

## 🔧 Available Scripts

- `npm start` - Run development server
- `npm test` - Launch test runner
- `npm run build` - Build for production

## 🤝 Contributing

Contributions are welcome! Fork the project, create a feature branch, and submit a Pull Request.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).
```

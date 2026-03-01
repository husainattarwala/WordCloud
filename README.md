# Word Cloud Visualization

A dynamic word cloud application built with React and D3.js that visualizes the frequency of words in user-inputted text.

## Features

- **Interactive Text Input**: Enter or paste any text into the textarea
- **Word Frequency Analysis**: Automatically calculates and displays the top 5 most frequent words
- **Dynamic Visualization**: Words are sized proportionally to their frequency
- **Smooth Animations**: 
  - Font size animates when words are first added
  - Both position and font size animate when text is updated
- **Stop Word Filtering**: Common words are filtered out for meaningful results
- **Responsive Design**: Clean, centered interface for easy interaction

## How to Use

1. Enter text in the textarea
2. Click "Generate WordCloud" button
3. Watch the animated word cloud display the top 5 most frequent words
4. Update the text to see smooth position and size transitions

## Installation

```bash
npm install
```

## Running the App

```bash
npm start
```

The app will open at `http://localhost:3000`

## Building for Production

```bash
npm run build
```

## Technologies Used

- **React**: UI component library
- **D3.js**: Data visualization and animations
- **CSS**: Styling and responsive design

## Project Structure

```
WordCloud/
├── src/
│   ├── App.js           # Main React component
│   ├── App.css          # Styling
│   ├── index.js         # Entry point
│   └── index.css        # Global styles
├── public/
│   └── index.html       # HTML template
├── package.json         # Project dependencies
└── README.md            # This file
```

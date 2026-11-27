# Shiny Pokédex API

A simple web application that displays Pokémon names and their shiny variants using real-time data retrieved from the PokéAPI.

## Live Demo

[View the Shiny Pokédex](https://blindedbraille.github.io/pokedex-API/)

## Project Overview

This project explores how JavaScript can interact with an external REST API to retrieve, process, and dynamically display data on a webpage.

The application automatically fetches Pokémon data and displays each Pokémon's name alongside its shiny sprite.

## Features

- Automatically retrieves Pokémon data from PokéAPI.
- Displays Pokémon names and shiny variants.
- Dynamically generates HTML content using JavaScript.
- Uses asynchronous functions and the Fetch API.
- Requires no API key or additional dependencies.

## Technologies Used

- **HTML5** — Webpage structure.
- **JavaScript** — API integration and dynamic content.
- **JSON** — Processing API response data.
- **PokéAPI** — Pokémon data and sprites.
- **GitHub Pages** — Website hosting.

## How It Works

1. JavaScript sends a request to PokéAPI.
2. The API returns Pokémon data in JSON format.
3. JavaScript extracts each Pokémon's name and ID.
4. The corresponding shiny sprite is retrieved.
5. The Pokémon names and images are displayed on the webpage.

## API Reference

PokéAPI: https://pokeapi.co/

Endpoint:
https://pokeapi.co/api/v2/pokemon

## Project Structure

    pokedex-API/
    ├── index.html
    └── README.md

## Getting Started

1. Clone or download this repository.
2. Open `index.html` in a web browser.
3. Ensure you have an active internet connection.
4. The Pokémon data will load automatically.

## Future Improvements

- Pokémon search functionality.
- Pokémon type filters.
- Regular and shiny sprite toggle.
- Responsive card-based layout.
- Pagination and additional Pokémon.
- Individual Pokémon information and statistics.

## Learning Objectives

- Understanding REST APIs.
- Working with JSON data.
- Using async/await and the Fetch API.
- Manipulating the DOM with JavaScript.
- Deploying a website using GitHub Pages.

## Credits

Pokémon data and sprites are provided by PokéAPI.

This is an educational fan project and is not affiliated with Nintendo, Game Freak, or The Pokémon Company.

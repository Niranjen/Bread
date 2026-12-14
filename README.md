# Bread


An interactive, accessible bread recipe calculator designed to simplify bread-making by automatically adjusting ingredient quantities based on the selected bread type and number of loaves.

The website provides a straightforward, user-friendly experience for both beginners and experienced bakers, with a particular emphasis on accessibility, usability and responsive design.

## Features

- **Automatic ingredient calculation:** Dynamically adjusts ingredient quantities based on the number of loaves selected.
- **Multiple bread varieties:** Supports White Bread, Whole Wheat, Sourdough, Brioche and Focaccia.
- **Recipe instructions:** Provides step-by-step baking instructions.
- **Accessibility:** Includes high-contrast modes, adjustable text sizes, keyboard navigation and screen-reader support.
- **Text-to-speech:** Reads recipe instructions aloud with adjustable speech speed and playback controls.
- **Responsive design:** Adapts to desktop, tablet and mobile screen sizes.
- **Privacy:** Recipe calculations are performed locally within the browser.
- **Lightweight architecture:** Built using native web technologies without external frameworks or backend services.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Semantic structure and accessibility |
| CSS3 | Styling, responsive layouts and accessibility modes |
| JavaScript | Recipe calculations and interactive functionality |
| Web Speech API | Text-to-speech functionality |
| WAI-ARIA | Enhanced screen-reader accessibility |

## How It Works

Users select their preferred bread variety and enter the desired number of loaves. The application automatically recalculates the ingredient quantities using the selected recipe as a baseline.

The general calculation is:

**Required ingredient quantity = Quantity per loaf × Number of loaves**

This eliminates manual calculations and reduces measurement errors when scaling recipes.

## Project Structure

```
bread-website/
├── index.html
├── styles.css
├── script.js
└── README.md
```

## Getting Started

1. Clone or download the repository.
2. Open the project directory.
3. Open `index.html` in a supported web browser.

Alternatively, the website can be launched using the Live Server extension in Visual Studio Code.

No additional dependencies, API keys or database configuration are required.

## Design Principles

The project is developed around the following principles:

- Separation of structure, presentation and application logic.
- Maintainable and extendable code.
- Accessibility-first design.
- Minimal external dependencies.
- User privacy and simplicity.

## Future Improvements

- Ingredient measurement unit conversion.
- Custom recipe creation.
- Nutritional information calculation.
- Baker's percentage calculator.
- Offline support through Progressive Web App technology.
- Multilingual recipe instructions.
- Additional bread varieties and dietary alternatives.

## Limitations

Text-to-speech availability and voice quality depend on browser and operating system support. Ingredient scaling is mathematical; fermentation times, baking temperatures and other preparation conditions may require additional adjustments.

## Contributions

Suggestions, bug reports and contributions are welcome through GitHub issues and pull requests.

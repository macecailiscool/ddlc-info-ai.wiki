# DDLC AI

Welcome to the DDLC AI GitHub Wikis page! Here, you will find detailed information about the DDLC AI project, including its features, usage instructions, customization options, and more.

## Contents

- [Introduction](#introduction)
- [Features](#features)
- [Usage](#usage)
- [Customization](#customization)
- [Contributions](#contributions)
- [License](#license)
- [Disclaimer](#disclaimer)
- [Credits](#credits)
- [Acknowledgments](#acknowledgments)

## Introduction

The DDLC AI, created by Mace Cail, is an AI-powered chatbot specifically designed to answer questions related to the popular game "Doki Doki Literature Club" (DDLC). It utilizes a custom XML database meticulously crafted by Mace Cail, containing comprehensive information about the characters, storyline, development, music, and other aspects of DDLC.

## Features

- Provides accurate and detailed answers to a wide range of questions related to DDLC.
- Covers various topics, including characters, storyline, development, music, and more.
- Utilizes a custom XML database developed by Mace Cail for efficient and precise information retrieval.
- User-friendly interface for seamless interaction with the AI.
- Customizable database for expanding the knowledge base.

## Usage

Using the DDLC AI is simple. Follow these steps to get started:

1. Clone the repository or download the source code to your local machine.
2. Open the `index.html` file in a web browser.
3. Type your DDLC-related question in the input field provided.
4. Click the "Ask" button to submit your question.
5. The AI will generate a response based on the custom XML database and display it on the page.

## Customization

The DDLC AI allows for customization and expansion of the knowledge base. The custom XML database, developed by Mace Cail, serves as the foundation for the AI's responses. To add more questions and answers or expand the existing content, modify the XML data within the JavaScript code. Locate the `xmlData` variable within the `<script>` tag in the HTML file and follow the provided structure to add new entries.

```javascript
// XML data embedded in the JavaScript code
var xmlData = `<?xml version="1.0" encoding="UTF-8"?>
  <database title="DDLC AI Database">
    <!-- Add more categories, entries, questions, and answers here -->
  </database>`;
```

## Contributions

Contributions to the DDLC AI project, developed by Mace Cail, are welcome. If you have any suggestions, bug reports, or feature requests, please open an issue on the project's GitHub repository. You can also submit pull requests with improvements or additions to the codebase.

## License

The DDLC AI project, developed by Mace Cail, is licensed under the [MIT License](https://opensource.org/licenses/MIT). Feel free to use, modify, and distribute the code according to the terms of the license.

## Disclaimer

The DDLC AI, developed by Mace Cail, is an unofficial project and is not affiliated with Team Salvato, the developers of Doki Doki Literature Club. The AI's responses are based on the information provided in the custom XML database and may not always reflect the official or complete knowledge of the game.

## Credits

The DDLC AI project was created by Mace Cail, with the custom XML database meticulously crafted by Mace Cail.

## Acknowledgments

Special thanks to Team Salvato for developing Doki Doki Literature Club and providing a memorable and unique gaming experience.

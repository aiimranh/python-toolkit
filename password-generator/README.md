# Advanced Custom Password Generator

A Python tool for generating highly customizable passwords with website-aware features.

## Features

- Include **website name** in password generation
- Include **website category** in password
- Include **website opening year** in password
- Add **custom unique string** and **unique numbers**
- Automatic **purpose-based** character inclusion
- Custom **two-character prefix and suffix** for output password

## Character Transition Features

Characters are programmatically transformed for enhanced security:
`A -> @`, `B -> &`, `E -> #`, `F -> £`, `m -> w`, and more.

## Usage Notes

- Capital letters in website name are included in the password (e.g., `FACEbook` uses only `FACE`)
- Unique password string and numbers accept both lowercase and uppercase
- Skip any feature by pressing `Enter`

## Requirements

- Python 3.x

## Screenshots

<img src="./screenshots/screenshot1.png" width="800" />
<img src="./screenshots/screenshot2.png" width="800" />

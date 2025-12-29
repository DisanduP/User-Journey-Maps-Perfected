# User Journey Map Converter

A Node.js CLI tool that converts Mermaid journey syntax into Draw.io XML format for creating professional user journey maps.

## Features

- Converts Mermaid journey diagrams to Draw.io compatible XML
- Generates swimlane layouts with connected nodes
- Supports multiple actors and journey sections
- Automatic emoji icons for different actor types
- Clean, professional output ready for diagrams.net

## Requirements

- Node.js (version 12 or higher)

## Installation

1. Clone or download the `converter.js` file
2. Ensure Node.js is installed on your system

## Usage

```bash
node converter.js <input.mmd> <output.drawio>
```

### Parameters

- `<input.mmd>`: Path to your Mermaid journey file (.mmd)
- `<output.drawio>`: Desired output filename (.drawio)

### Example

```bash
node converter.js my_journey.mmd my_journey.drawio
```

## Input Format

The converter expects Mermaid journey syntax. Here's the basic structure:

```
journey
title Your Journey Title
section Section Name
  Task Name: Score: Actor1, Actor2
  Another Task: Score: Actor
```

### Example Journey File

```
journey
title E-commerce Shopping Journey
section Discovery
  See Ad: 5: Marketing Touchpoints
  Social Media Buzz: 4: Marketing Touchpoints
section Purchase
  Add to Cart: 5: User Actions
  Checkout: 3: User Actions
```

### Key Elements

- **journey**: Starts the diagram
- **title**: Optional title for the map
- **section**: Groups tasks into phases
- **Task: Score: Actors**: Each task with a score (1-5) and associated actors

### Supported Actors

The converter automatically assigns emojis to common actor types:
- User Feelings/Emotions: 💭
- System/Touchpoints/App: ⚙️
- Actions/User: 👱
- Default: 📌

## Output

The tool generates a `.drawio` XML file that can be opened in:
- [diagrams.net](https://app.diagrams.net/) (recommended)
- Draw.io desktop application

The output includes:
- Swimlanes for each actor
- Connected rectangular nodes for tasks
- Professional styling with black borders and white backgrounds

## Examples

This repository includes several example journey maps:

- `sample_journey.mmd` - Basic user journey example
- `ecommerce_journey.mmd` - E-commerce shopping experience
- `app_onboarding_journey.mmd` - Mobile app onboarding
- `support_journey.mmd` - Customer support process
- `healthcare_journey.mmd` - Healthcare patient journey
- `learning_journey.mmd` - Online learning experience
- `travel_journey.mmd` - Travel booking process

Each has a corresponding `.drawio` file for immediate viewing.

## Customization

### Modifying the Converter

You can edit `converter.js` to customize:

- Lane widths and heights (`CONFIG` object)
- Node positioning and spacing
- Color schemes and styling
- Icon mappings in `getIconForActor()` function

### Advanced Mermaid Features

The converter supports standard Mermaid journey syntax. For more complex diagrams, you can extend the parser in the `parseMermaid()` function.

## Troubleshooting

- **File not found**: Ensure input file path is correct and file exists
- **Invalid syntax**: Check your Mermaid journey format matches the examples
- **Output not displaying**: Open `.drawio` files in diagrams.net, not a text editor

## Contributing

Feel free to submit issues or pull requests to improve the converter!

## License

This project is open source. Use at your own risk.

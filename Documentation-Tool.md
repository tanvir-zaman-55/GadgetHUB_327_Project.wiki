# Documentation Tools 

This page outlines the documentation tools utilized in this project to maintain clear and comprehensive documentation for CSS, HTML, and JavaScript code.

## Inline Documentation for CSS and HTML

For CSS and HTML, we use inline documentation to keep comments and explanations close to the code they describe. This helps developers quickly understand the purpose and functionality of the styles and markup.

### Example for CSS

```css
/* Main container style */
.container {
    display: flex;
    justify-content: center; /* Center content horizontally */
    align-items: center;    /* Center content vertically */
    height: 100vh;          /* Full viewport height */
    background-color: #f0f0f0; /* Light grey background */
}

/* Button style */
.button {
    padding: 10px 20px; /* Top-bottom and left-right padding */
    font-size: 16px;    /* Font size */
    color: #fff;        /* White text color */
    background-color: #007bff; /* Blue background */
    border: none;       /* No border */
    border-radius: 5px; /* Rounded corners */
    cursor: pointer;    /* Pointer cursor on hover */
}

.button:hover {
    background-color: #0056b3; /* Darker blue on hover */
}

```
### Example for HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sample Project</title>
    <!-- Link to external CSS file -->
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Main container -->
    <div class="container">
        <!-- Clickable button -->
        <button class="button">Click Me</button>
    </div>
</body>
</html>

```
## JSDoc for JavaScript

For documenting JavaScript, we use JSDoc, a markup language used to annotate JavaScript code. It helps generate comprehensive and organized documentation from the comments in the code.

### Example: JavaScript with JSDoc

```javascript
/**
 * Represents a point in 2D space.
 * @constructor
 * @param {number} x - The x-coordinate of the point.
 * @param {number} y - The y-coordinate of the point.
 */
function Point(x, y) {
    /**
     * The x-coordinate of the point.
     * @type {number}
     */
    this.x = x;

    /**
     * The y-coordinate of the point.
     * @type {number}
     */
    this.y = y;
}

/**
 * Calculates the distance from this point to another point.
 * @param {Point} point - Another point to calculate the distance to.
 * @returns {number} The distance between the two points.
 */
Point.prototype.distanceTo = function(point) {
    var dx = this.x - point.x;
    var dy = this.y - point.y;
    return Math.sqrt(dx * dx + dy * dy);
};
```
## Storybook for ReactJS

Storybook is an essential tool for developing UI components in ReactJS. It allows us to build and showcase components in isolation, making it easier to iterate and test different states and variations. Additionally, Storybook serves as living documentation, providing a visual representation of each component's usage and behavior.

### Example for React Component

```jsx
import React from 'react';
import Button from './Button';

export default {
  title: 'Button',
  component: Button,
};

const Template = (args) => <Button {...args} />;

export const Primary = Template.bind({});
Primary.args = {
  primary: true,
  label: 'Primary Button',
};

export const Secondary = Template.bind({});
Secondary.args = {
  primary: false,
  label: 'Secondary Button',
};

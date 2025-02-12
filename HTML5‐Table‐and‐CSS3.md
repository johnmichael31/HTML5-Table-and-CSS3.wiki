# Advanced HTML5

## Lecture Topics

### Multimedia: `<audio>` and `<video>`
Multimedia elements allow embedding of audio and video files directly into web pages without requiring third-party plugins.

#### `<audio>` Element

The `<audio>` tag is used to embed sound content. Common attributes include:

- `controls` - Displays playback controls.
- `autoplay` - Plays audio automatically when the page loads.
- `loop` - Replays audio continuously.
- `muted` - Starts playback muted.
- `preload` - Determines how the audio file is loaded.

Example:

```html
<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    Your browser does not support the audio element.
</audio>
```

Another example with multiple audio formats:

```html
<audio controls>
    <source src="audio.ogg" type="audio/ogg">
    <source src="audio.mp3" type="audio/mpeg">
    Your browser does not support the audio element.
</audio>
```

#### `<video>` Element

The `<video>` tag embeds video content. Common attributes include:

- `controls` - Displays playback controls.
- `autoplay` - Plays video automatically.
- `loop` - Repeats the video playback.
- `muted` - Mutes the video by default.
- `poster` - Specifies an image to display before playback.

Example:

```html
<video controls width="600">
    <source src="video.mp4" type="video/mp4">
    Your browser does not support the video tag.
</video>
```

Another example demonstrating subtitles:

```html
<video controls>
    <source src="movie.mp4" type="video/mp4">
    <track src="subtitles.vtt" kind="subtitles" srclang="en" label="English">
    Your browser does not support the video tag.
</video>
```

---

### Working with Tables: `<table>`, `<thead>`, `<tbody>`, `<tfoot>`

Tables organize data in a structured format using rows and columns.

#### Basic Table Structure

```html
<table border="1">
    <thead>
        <tr>
            <th>Header 1</th>
            <th>Header 2</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Data 1</td>
            <td>Data 2</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td colspan="2">Footer</td>
        </tr>
    </tfoot>
</table>
```

Example with row and column spanning:

```html
<table border="1">
    <thead>
        <tr>
            <th colspan="2">Title</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="2">Merged Cell</td>
            <td>Data 1</td>
        </tr>
        <tr>
            <td>Data 2</td>
        </tr>
    </tbody>
</table>
```

---

### Accessibility Basics: ARIA Roles and Attributes

ARIA (Accessible Rich Internet Applications) improves web accessibility.

#### Common ARIA Attributes:

- `role` - Defines the purpose of an element (e.g., `role="button"`).
- `aria-label` - Provides an accessible label.
- `aria-hidden` - Hides content from screen readers.
- `aria-live` - Specifies dynamic content updates.

Example:

```html
<button aria-label="Submit Form">Submit</button>
```

Example with live regions:

```html
<div aria-live="polite">Loading content...</div>
```

---

## Lab Activity

1. Embed an audio and video file with playback controls.
2. Create an accessible table using `<thead>`, `<tbody>`, and `<tfoot>`.
3. Add ARIA attributes to improve accessibility.

---

# Introduction to CSS3

## Lecture Topics

### Syntax and Selectors

CSS syntax consists of selectors and declarations.

```css
selector {
    property: value;
}
```

#### Common Selectors:

- Element selector: `p { color: blue; }`
- Class selector: `.container { padding: 10px; }`
- ID selector: `#header { font-size: 20px; }`
- Group selector: `h1, h2 { font-weight: bold; }`

---

### The Box Model

Defines how elements are displayed.

- **Content** - The actual content inside an element.
- **Padding** - Space between content and border.
- **Border** - Surrounds the padding.
- **Margin** - Space outside the border.

Example:

```css
div {
    margin: 10px;
    border: 2px solid black;
    padding: 5px;
}
```

---

### Colors, Backgrounds, and Borders

#### Color Properties:

- Named colors: `color: red;`
- HEX: `color: #ff0000;`
- RGB: `color: rgb(255, 0, 0);`

#### Background Properties:

```css
body {
    background-color: lightgray;
    background-image: url("image.jpg");
    background-size: cover;
}
```

#### Borders:

```css
div {
    border: 2px solid blue;
    border-radius: 10px;
}
```

---

## Lab Activity

1. Style a simple webpage using CSS.
2. Create a card layout using CSS properties like border, padding, and background.
3. Design a webpage with a multimedia section, table, and accessible elements.

Example:

```css
.card {
    width: 300px;
    padding: 20px;
    border: 1px solid #ddd;
    box-shadow: 2px 2px 10px rgba(0,0,0,0.1);
}
```

---

This document provides a structured approach to teaching **Advanced HTML5 and CSS3** with both theoretical and practical exercises.



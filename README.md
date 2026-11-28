
# DigiHub HTML Foundations

## Assignment 2.2 - Fix the Head

## Project Overview

This project demonstrates the correct implementation of HTML document metadata and explains the difference between browser-facing metadata and visible webpage structure.

The webpage uses valid HTML5 markup, semantic HTML elements,
UTF-8 character encoding, viewport settings, author metadata, a descriptive title, a meta description, and a favicon.

## Implemented Requirements

- Correct document language attribute.
- UTF-8 character encoding.
- Descriptive page title.
- Concise meta description.
- Viewport meta tag.
- Author metadata.
- Favicon using a correct relative file path.

---

## Theory Questions and Answers

### 1. What is the difference between `<head>` and `<header>`?

The `<head>` element contains information about an HTML document, such as its title, character encoding, metadata, and links to external resources. Its contents are generally not displayed within the visible webpage.

The `<header>` element contains introductory content that is visible to users, such as headings, logos, introductory paragraphs, and navigation links.

The main difference is that `<head>` provides information about the document, while `<header>` provides introductory content within the visible webpage.

Example:

```html
<head>
    <title>My Website</title>
</head>

<body>
    <header>
        <h1>Welcome to My Website</h1>
    </header>
</body>
```

In this example, the title appears in the browser tab, while the heading appears on the webpage.

### 2. Why does `<title>` matter to users and search engines?

The `<title>` element defines the title of an HTML document.
It helps users identify a webpage when switching between browser tabs, viewing bookmarks, or browsing search results.
Search engines use the page title as one of the signals for understanding the topic and relevance of a webpage.
They may also display it as the clickable title in search results.

A useful page title should be descriptive, concise, relevant, and unique to the webpage.

Example:

```html
<title>Fix the Head | DigiHub Assignment 2.2</title>
```

This title clearly identifies the webpage and its purpose.

### 3. What does UTF-8 mean in practical terms?

UTF-8 stands for Unicode Transformation Format - 8-bit.
It is a character encoding system that allows computers and browsers to represent characters from different languages, including letters, numbers, and symbols.

In practical terms, UTF-8 helps ensure that special characters are displayed correctly instead of appearing as corrupted or unreadable text.

Example:

```html
<meta charset="UTF-8">
```

UTF-8 supports characters such as:

- Nigerian Naira: ₦
- Euro: €
- Copyright symbol: ©
- French: café
- Yoruba: Ẹ káàárọ̀

The HTML file should also be saved using UTF-8 encoding.

### 4. Why is the document lang important?

The `lang` attribute specifies the primary language of an HTML document.

It is important because it helps screen readers pronounce words correctly, supports browser translation tools, and helps software identify the language of the content.

This improves accessibility, especially for users who depend on assistive technologies.

Example:

```html
<html lang="en">
```

The value `en` indicates that the primary language of the webpage is English.

### 5. What problem does the viewport meta tag help prevent?

The viewport meta tag helps prevent webpages from being displayed at an inappropriate width or appearing too small on mobile devices.

Without it, mobile browsers may render a webpage using a wider desktop-style viewport and then shrink the content to fit the screen. This can make text difficult to read and require users to zoom in or scroll unnecessarily.

Example:

```html
<meta name="viewport"
      content="width=device-width, initial-scale=1.0">
```

The `width=device-width` setting makes the viewport match the width of the device, while `initial-scale=1.0` sets the initial zoom level.

The viewport tag supports responsive design, although additional CSS may be needed for complex layouts.

### 6. What makes a useful meta description?

A useful meta description provides a short, clear, accurate, and relevant summary of a webpage's content.

It helps users understand what to expect before visiting the webpage. Search engines may display the description as a snippet in search results.

A useful meta description should:

- Accurately describe the webpage.
- Be concise and easy to understand.
- Use relevant keywords naturally.
- Avoid misleading information.
- Avoid unnecessary keyword repetition.
- Be unique to the webpage.

Example:

```html
<meta name="description"
      content="Learn how HTML metadata, document language,
      character encoding, viewport settings, and favicons
      improve webpage usability and accessibility.">
```

A well-written meta description can encourage users to visit the webpage, although it does not guarantee higher search engine rankings.

---

## Favicon Implementation

The favicon is stored inside the images folder and referenced using a relative file path.

```html
<link rel="icon" type="image/x-icon"
      href="images/favicon.ico">
```

This relative path allows the browser to locate the favicon within the project folder.

## Project Structure

```text
digihub-html-fix-the-head/
├── index.html
├── README.md
├── images/
│   └── favicon.ico
└── screenshots/
```

## Tools Used

- Visual Studio Code
- Google Chrome
- HTML5
- Markdown
- W3C Nu HTML Checker
- GitHub
- GitHub Pages

## HTML Validation

The revised HTML document was successfully validated using the W3C Nu HTML Checker.

### Validation Results

- Errors: 0
- Warnings: 0
- Status: Passed

The validation confirms that the revised HTML document meets the HTML markup requirements checked by the validator.

### Validation Evidence

![Successful HTML Validation](screenshots/html-validation-revised.png)

[W3C Nu HTML Checker](https://validator.w3.org/nu/)

## Resubmission Improvements

I improve metadata implementation, concept understanding, HTML validity, and evidence presentation.

The following improvements were made:

- Answered all six required theory questions.
- Included detailed explanations and HTML examples.
- Corrected Markdown formatting for HTML tags.
- Improved the HTML document structure.
- Verified all seven metadata requirements.
- Confirmed the favicon and relative file path.
- Tested the webpage using Chrome's mobile device tools.
- Validated the revised HTML with zero errors and warnings.
- Captured updated screenshoots as supporting evidence.

## Submission Evidence

### 1. HTML Source Code

![HTML Source Code](screenshots/html-source-code.png)

### 2. Metadata Verification

![Metadata Verification](screenshots/metadata-verification.png)

### 3. Console Verification

![Console Verification](screenshots/console-verification.png)

### 4. Favicon and Browser Title

![Favicon Verification](screenshots/favicon-verification.png)

### 5. Mobile Viewport Test

![Mobile Viewport](screenshots/mobile-viewport.png)

### 6. Revised Webpage Preview

![Revised Webpage](screenshots/webpage-preview-revised.png)

### 7. Theory Questions and Answers

All six required theory questions are answered in detail
in the Theory Questions and Answers section above.

![README Preview](screenshots/readme-preview.png)

## Live Website

[View Published Website](https://favi-oj.github.io/digihub-html-fix-the-head/)

## GitHub Repository

[View Source Code](https://github.com/favi-oj/digihub-html-fix-the-head)

## Published Website Verification

The assignment has been successfully deployed using GitHub Pages.

### Published Website Preview

![Published Website](screenshots/published-website-revised.png)

### Published HTML Validation

The published webpage was checked using the W3C Nu
HTML Checker.

- Errors: 0
- Warnings: 0
- Status: Passed

![Published HTML Validation](screenshots/published-html-validation.png)

### Final Submission Links

- [GitHub Repository](https://github.com/favi-oj/digihub-html-fix-the-head)
- [Live Website](https://favi-oj.github.io/digihub-html-fix-the-head/)
- [Validate Published Website](https://validator.w3.org/nu/?doc=https%3A%2F%2Ffavi-oj.github.io%2Fdigihub-html-fix-the-head%2F)

## Conclusion

This assignment demonstrates my understanding of HTML metadata, semantic document structure, accessibility, character encoding, mobile viewport settings, page titles, meta descriptions, and relative file paths.

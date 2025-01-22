# Accessibility Guidelines

At Techtonica, we strive to meet the accessibility needs of all users. Below are guidelines for properly using alt-text on our site. As defined by Susan Robertson, the alt attribute is meant to provide "alternate text" descriptions of images to ensure that people do not miss out on information conveyed by graphics. (Source: [Using alt text properly](https://www.a11yproject.com/posts/alt-text/))

## Can Alt-Text Have Line Breaks?

In a [short article on coding alt text](https://www.tpgi.com/short-note-on-coding-alt-text/) by Steve Faulkner, he determined that we should not use line breaks in alt-text. Reading of the alt text may stop at the end of a line. When resuming, the screen reader may announce the object role (e.g., “graphic”) at the start of each new line.

### Examples:

- **With line breaks in alt-text**:

```html
<img alt="Having no line breaks in HTML code of alt attributes produces better UX,
than
having
line
breaks.">
```

**This may be read aloud as:**
* "Graphic, Having no line breaks in HTML code of alt attributes produces better UX, graphic, than, graphic, having, graphic, line, graphic, breaks."

## How Long Should Alt-Text be?
#### Keep Your Alt Text Fewer Than 125 Characters

- Screen-reading tools typically stop reading alt text at around 125 characters. Long alt text can be cut off awkwardly, preventing users from receiving the complete description. To ensure full readability, it's recommended to keep your alt text fewer than 125 characters.

## What if the Text is Extensive?
If an image contains a long testimonial that is critical to the content, it's best to provide a more general alt-text and link to the full testimonial in the surrounding content. This ensures accessibility without overwhelming screen readers.

```html
<img alt="Techtonica testimonial from Bad Bunny: 'I love Techtonica!' See full testimonial by clicking on the image.">
```
## Should we include emojis?
- **In short, no!** While emojis can add personality and context to content, they pose challenges for accessibility and inclusivity.

- **Screen Readers**: Screen readers interpret emojis based on their Unicode descriptions. These descriptions vary across platforms, which can lead to confusion. For instance, an emoji that looks joyful on one platform might seem solemn on another.
- **Distraction**: When multiple emojis are used together, screen readers announce each emoji's description individually. This can overwhelm and distract users.

  - **Example**: A string of emojis like 🐶🌟🎉 might be read aloud as “dog face, glowing star, party” (Source: [Tiny Blog - Emojis and Accessibility](https://www.tiny.cloud/blog/emojis-and-accessibility/))

## Should we use special characters? 
In most cases, special characters should be avoided in accessible content unless they are essential to the message. Here’s why:

- **Screen Reader Compatibility:** Special characters can be misinterpreted or skipped by screen readers, making the content harder to understand.
- **Clarity:** Using plain English with standard punctuation is quicker and easier for users to process.
- **Broad Accessibility:** Avoiding Unicode characters ensures your content is accessible to the widest possible audience. (Source: [How special characters and symbols affect screen reader accessibility](https://business.scope.org.uk/accessibility-screen-readers-special-characters-and-unicode-symbols/))

## Tips for Good Alt-Text

- **Be Descriptive**: Accurately describe the content or function of the image. For example, instead of saying "image of a dog," say "a golden retriever running in a park."

- **Be Concise**: Keep it brief—around 125 characters or fewer—without losing meaning.

- **Be Context-Aware**: The alt-text should consider the surrounding content and how the image relates to it. If the image is part of a link or button, describe its role in that context.

- **Avoid Redundancy**: Do not repeat information already provided in nearby text. For instance, if the surrounding text says "Contact Us," there's no need to describe a phone icon as "phone icon for contacting us." (Source: [Image Alt Text: What It Is, How to Write It, and Why It Matters to SEO](https://blog.hubspot.com/marketing/image-alt-text))

### Some Examples:

- **Example 1**: A logo: "Techtonica logo"
- **Example 2**: A diagram: "Diagram of Soil Layers on Earth, from top going down: organic layer, topsoil layer, subsoil layer, parent rock layer, and last bedrock layer."
- **Example 3**: A photo: "Harvard’s Memorial Church with grand columns and hanging banners displaying Harvard shields." (Source: [Harvard's Digital Accessibility​ Site](https://accessibility.huit.harvard.edu/describe-content-images))
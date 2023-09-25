# Self-Directed Learning - GitHub Discussions Board

During our self-directed learning phase, we use our [GitHub Discussions Board](https://github.com/orgs/neuefische/discussions) to ask and answer questions. The following guide will help you to get started with the GitHub Discussions Board.

## How to use the GitHub Discussions Board

Our discussion board is part of the neuefische organization on GitHub. You can find it here: [GitHub Discussions Board](https://github.com/orgs/neuefische/discussions). As a member of the neuefische organization you can create new topics and comment on existing ones.

### Steps to create a new topic

1. Click on the `New Discussion` button

   ![New Discussion Button](https://github.com/neuefische/questions/blob/update/assets/new-discussion.png?raw=true)

2. Select the correct category for your question: **Web: Self-directed learning** and click on the `Get started` button
   ![Select Category](https://github.com/neuefische/questions/blob/update/assets/select-category.png?raw=true)

3. Give your topic a title and write your question in the text field. You can use markdown to format your text. See [the next section](#how-to-ask-questions) for examples of how you can write your questions.

   ![Create Topic](https://github.com/neuefische/questions/blob/update/assets/post-discussion.png?raw=true)

4. When you are done click on the `Start discussion` button. Your post will now be visible to others and they can start answering your question.

### What happens after you have posted your question?

After you have posted your question, others can start answering your question. You will get a notification when someone has answered your question. You can then reply to their answer and ask for further clarification or let them know if their answer has helped you.

👉 If you have found a solution to your problem, you can mark the answer as the solution. This will help others to find the solution to your question.

👉 If you have found a solution to your problem, write a comment with the solution to your question and mark the answer as solution.

## How to ask questions

If you are asking yourself how to write a good question, here are some examples for different types of questions.

### Questions about our challenges

If you have a question about a challenge, please make sure to include the following informations:

- Add the name of the challenge
- Add the name of the session where the challenge is located
- Provide a link to the challenge
- Add the code you have written so far
- Explain what you have tried so far to solve the problem
- Optional: Explain what you think the problem might be
- Optional: Add error messages you are getting

#### Example

**Title:** Challenge: My Pokemon Fanpage (CSS Flexbox)

**Text:**

**Problem:** I tried to figure out how I can style the headings according to task 6, but I cannot solve the following subtask: <i>The right border should end with the last character of the title.</i>

**Code:**

- [Link to Codesandbox](https://codesandbox.io/s/css-basics-pokemon-fanpage-github-discussions-board-example-t5cy5q?file=/css/styles.css:2816-2847)

```css
.subtitle {
  border-left: 3px solid gold;
  border-right: 3px solid gold;
  display: none;
  padding: 15px;
}
```

**What I have tried so far:**

- I tried to add `display: block` to the `.subtitle` class, but that didn't work.
- And I also tried to add `display: none` to the `.subtitle` class, but that didn't work either.
- Now the `h2` elements are not visible anymore.

**What I think the problem might be:**

- I think the problem might be that I have to change the value for the `display:` property to the `.subtitle` class, but I am not sure.

### Questions about a specific web development topic

If you have a question about a specific topic, please make sure to include the following information:

- Add the topic you are asking about
- Describe the context in which you are asking the question
- If you have tried to write some code regarding this topic, please include the code you have written so far (link to codesandbox, github repo, etc.)
- Add links to resources you have already looked at and have been helpful

#### Example

**Title:**

How to select every second child with CSS

**Text:**

I am trying to select every second child of a parent element with CSS, but I cannot figure out how to do it. I have tried to use the `nth-child` selector, but I cannot get it to work. I have also looked at the following resources, but I still don't understand how to do it:

- [MDN: Pseudo-classes](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes)
- [MDN: :nth-child()](https://developer.mozilla.org/en-US/docs/Web/CSS/:nth-child)
- [CSS Tricks: nth-child](https://css-tricks.com/almanac/selectors/n/nth-child/)

**Code:**

- [Link to Codesandbox](https://codesandbox.io/s/css-nth-child-github-discussions-board-example-9y6rcc?file=/css/styles.css)

I tried to use the `nth-child` selector for a list of elements, but it doesn't work. I think I did understand the documentation correctly, but somehow all list items now have the same background-color and not every second.

### Questions about coding problems in your own project (personal website, quiz app, other recap projects, etc.)

Check our guide with tips on [how to ask questions about your own projects](https://github.com/neuefische/questions/wiki/Web:-Capstone-Projects-%E2%80%90-How-to-ask-good-questions).

## Code formatting

If you want to include code in your question, you can use markdown to format your code. You can find more information about markdown here: [Markdown Guide](https://www.markdownguide.org/basic-syntax/)

#### Inline code

If you want to include code inline, you can use backticks to format your code. For example:

```
`const myVariable = 'Hello World'`
```

will be rendered as `const myVariable = 'Hello World'`

#### Code blocks

If you want to include a code block, you can use three backticks to format your code. For example:

```
const myVariable = 'Hello World'
```

#### Syntax highlighting

If you want to include a code block with syntax highlighting, you can use three backticks and the name of the language you want to highlight.

- For JavaScript use `js`
- For HTML use `html`
- For CSS use `css`
- For React use `jsx`

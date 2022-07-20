You have a question and want to get a fast reply.  

To be able to give the best support we recommend following these steps when you create your question:

- Write a short and concise question as title.
- Explain the question in the body.
- Add a link to the code you are referring to (this will help us understand the bigger picture or context around it).
- Try to isolate the problem in a Codesandbox.
- If there is no code, then please provide useful information i.e. logs or error messages.
- Use code-blocks, it helps when reading the question
- Be patient, sometimes an answer requires some research.
- The easier it is to understand the question, the faster we can give a reasonable answer.
- If you cannot ask the question in english, feel free to use german.

> :bulb: Hint  
> There are no stupid questions.  
> Some questions are just incomplete or hard to understand.


## Code blocks

### JavaScript

````
```js
const a = "A";
```
````

```js
const a = "A";
```

### React

````
```jsx
function Hello() {
  return <div>Hello</div>
}
```
````

```jsx
function Hello() {
  return <div>Hello</div>
}
```

### Terminal (also logs)

````
```shell
To git@github.y-github-username/my-github-repository.git
 ! [rejected]        main -> main (non-fast forward)
error: failed to push some refs to 'git@github.com:my-github-username/my-github-repository.git'
```
````

```shell
To git@github.y-github-username/my-github-repository.git
 ! [rejected]        main -> main (non-fast forward)
error: failed to push some refs to 'git@github.com:my-github-username/my-github-repository.git'
```

## Example 1

### Title

**Git prevents me from pushing to remote repository**

### Body

I tried to push my latest commits but I can't.

Here's the error:

```shell

To git@github.y-github-username/my-github-repository.git
 ! [rejected]        main -> main (non-fast forward)
error: failed to push some refs to 'git@github.com:my-github-username/my-github-repository.git'

```

## Example 2

### Title

**My Vercel deployment failed**

### Body

My latest Vercel deployment is failing.

Here's the log:

```shell

Cloning github.com/pixelass/pwa-template (Branch: gh-pages, Commit: 1e299e2)
--
17:46:35.425 | Cloning completed: 609.277ms
17:46:36.265 | Looking up build cache...
17:46:45.546 | Build cache downloaded [102.92 MB]: 8699.803ms
17:46:45.847 | Running "vercel build"
17:46:46.451 | Vercel CLI 27.1.4
17:46:46.848 | Your application is being built using `next build`. If you need to define a different build step, please create a `vercel-build` script in your `package.json` (e.g. `{ "scripts": { "vercel-build": "npm run prepare && next build" } }`).
17:46:46.850 | Installing dependencies...
17:46:47.316 | yarn install v1.22.17
17:46:47.333 | warning package.json: No license field
17:46:47.343 | info No lockfile found.
17:46:47.349 | warning No license field
17:46:47.351 | [1/4] Resolving packages...
17:46:47.352 | [2/4] Fetching packages...
17:46:47.353 | [3/4] Linking dependencies...
17:46:57.487 | [4/4] Building fresh packages...
17:46:57.492 | success Saved lockfile.
17:46:57.497 | Done in 10.19s.
17:46:57.518 | Warning: Could not identify Next.js version, ensure it is defined as a project dependency.
17:46:57.711 | Error: No Next.js version could be detected in your project. Make sure `"next"` is installed in "dependencies" or "devDependencies"

```

## Example 3

### Title

**Old todos are deleted when I add a new one**

### Body

I want to add a new todo in my todo app. The new todo is showing up as expected but old todos disappear.

Here is the relevant code:

```jsx
onSubmit={(event_) => {
  event_.preventDefault();
  setTodos([{ id: nanoid(), value, done: false }]);
  setValue("");
}}
```

I created a Codesandbox to illustrate this problem: https://codesandbox.io/s/react-todo-app-lifting-up-state-forked-ljg6mm?file=/src/App.jsx

## Example 4 (via [Dana Neuhäusel](https://github.com/dananhsl))

### Title

Make the entire item draggable (not just the handle) | DND-kit

### Body

Hey! I implemented a drag and drop feature for the bank accounts on the dashboard with [DND-Kit](https://docs.dndkit.com/). Now there’s one small issue: I don’t want a button on my component to make it drag-n-droppable but want the component itself to do so. It works fine now but the error is, that I am now (almost) unable to access the buttons on the component except for when I spam click them. I tried changing the z-index and wrapping the buttons in a div with a higher z-index but both didn’t work.

- Depolyment: https://capstone-project-git-feature-drag-and-drop-dananhsl.vercel.app/
- Sourcecode: https://github.com/dananhsl/capstone-project/pull/45

## Example 5 (via [Mareikel Boßelmann](https://github.com/mbosselmann))

Link to actual question: https://github.com/neuefische/questions/discussions/11

### Title

**Problem mit Card Komponente und Styled Components**

### Body

Hallo,
gerade arbeite ich an meiner Card Komponente und bekomme eine Fehlermeldung, die ich nicht verstehe. Sie bezieht sich anscheinend auf meine Styled Component und wird von ESLint erzeugt. 

Ich habe meinen aktuellen Stand committed und gepusht. [Dieser ist unter diesem Link erreichbar.](https://github.com/mbosselmann/capstone-template-test/commit/d28b15bfea07ab0ce4839739aadaa35843ee89ec) Der Branch heißt `card`.

**Beschreibung des Fehlers:**
**Wie kann man den Fehler reproduzieren?**
Direkt beim Starten des Development Servers wird diese Fehlermeldung im Browser angezeigt.
**Wo und wann tritt er auf?**
Direkt beim Starten des Development Servers.
**Was wird erwartet, was passiert?**
Ich erwarte, dass meine Komponente ohne Fehlermeldung rendert. Klicke ich die Fehlermeldung weg, wird diese trotzdem angezeigt, aber wenn ich den Development Server neustarte oder den Browser refreshe taucht die Fehlermeldung erneut auf.
**Was sind die Fehlermeldungen?**
```
ERROR

[eslint] 
src/components/Card/Card.js
  Line 18:17:  'styled' is not defined  no-undef

Search for the keywords to learn more about each error.
```
**Was habe ich bereits ausprobiert:**
Ich habe bereits nach diesem Fehler online gesucht und ich habe probiert die Styled Component neu zu schreiben, weil ich dachte, dass ich einen Fehler in der Syntax habe. Dennoch taucht dieser Fehler immer wieder auf.

Vielen Dank für eure Hilfe!
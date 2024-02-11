## Good morning,

For a good user experience, I would like to keep the previous scroll position when a back link is clicked.
This avoids the user having to scroll from the top all the way down to their previous scroll position. Unfortunately, the solutions I've tried have not worked out.

## Steps to reproduce
1. Link to our project: [https://capstone-event-app.vercel.app/](https://capstone-event-app.vercel.app/)
2. Scroll down to one of the lower event cards
3. Clicking on one of them leads to the details route and card
4. Clicking on the Back Link leads to the very top home page, instead of the previous scroll position, where the card was clicked.

## I have tried the following: (Note: this code is not one the main, but still in a locoal test branch)

1. Giving the Link a scroll={false} attribute as described in the [next docs](https://nextjs.org/docs/pages/api-reference/components/link) (section "Disable scrolling to the top of the page") to prevent the default behaviour of Links automatically scrolling to the top

`      <Link href="/" scroll={false}>
        Back
      </Link>`


2. Instead of using a Link, I tried to give the same attribute to a button with a handler function to redirect me to the home page.

`      const handleClick = () => {`
       `router.push("/", undefined, { scroll: false });`

     <button onClick={handleClick}>Back</button> 
  }
`

Both versions did not work, I always get scrolled to the top of the home page. 
What I have also tried is, since we are working on the prehistoric version 13.4.7 of nextjs, to update to 13.5.1. Also without success.

## Question: 
Why does the scroll={false} not work as described in the docs? I don't get error message, it simply has no effect.
What are alternative solutions without having to write 50 lines of code with useEffect and useRouter? 🫠

Thank you, good night.




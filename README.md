# Character-pages

## API
Rick and Morty API: https://rickandmortyapi.com/api/character

## How paging works
1. What does ?page= in the URL do?
  1a. ?pages= tells the API to send a group of 20 characters. ?page=1 sends the first group of 20 and ?page=2 sends the second group of 20.

2. What does your page variable do when someone clicks Next?
  2a. My page variable remembers which page I'm on. Clicking Next adds 1 to it, then loadPage fetches again with the new number in the URL.

3. How does your code know there are 42 pages, and how do the buttons stop at the ends?
  3a. The API sends the total number of characters in data.info.count. I divide it by 20 and round up with Math.ceil to get 42. Then I turn off Prev on page 1 and Next on page 42 with .disabled.

## Live site
https://jessparker66.github.io/Character-pages/
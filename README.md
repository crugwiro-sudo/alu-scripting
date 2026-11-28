# api_advanced

Python scripts that query the Reddit API (https://www.reddit.com).

- 0-subs.py: number_of_subscribers(subreddit) returns the total subscribers, or 0 if the subreddit is invalid
- 1-top_ten.py: top_ten(subreddit) prints the titles of the first 10 hot posts, or None if invalid
- 2-recurse.py: recurse(subreddit) recursively returns a list of all hot post titles, or None if invalid
- 3-count.py: count_words(subreddit, word_list) recursively counts keywords in hot post titles and prints them sorted

## Notes

- A custom User-Agent is set on every request.
- Redirects are not followed, so invalid subreddits are detected.
- Requires Python 3 and the requests module.

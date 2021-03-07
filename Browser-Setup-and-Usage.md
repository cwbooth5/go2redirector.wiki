The easiest way to use the go2 redirector is to make it a custom search engine in the browsers you use. This allows you to type a keyword, a space, then whatever input you would have typed into the go2 redirector's search box. Your browser should enter whatever you typed in as a search. If that input to the redirector was for a real keyword or tag, you're going to get redirected immediately.

This is the suggested setup, since it doesn't require you to modify your URL bar behavior in any other way. Each browser has a slightly different way of adding a custom keyword search.

## Firefox

1. Open `localhost:8080` (or whatever URL you run your redirector on) in Firefox.
2. Right-click on the search box next to **go2** on the upper left of the page.
3. Select "Add Keyword for this Search"
4. Set a keyword of `go2`

## Chrome

1. Open settings.
2. Navigate to "Manage search engines".
3. Click the "Add' button.
4. For the **Search engine** field, choose a descriptive name.
5. for the **Keyword** field, use `go2`.
6. For the URL, enter `http://localhost:8080/?keyword=%s`

# Usage

Once your browser is set up, you can access the redirector using combinations of keywords, tags, and optional parameters. Here are the different types of redirects one could enter.

1. A bare keyword - `go2 yourkeyword`
2. A keyword and tag - `go2 yourkeyword/tagname`
3. A keyword, tag, and substitution parameter - `go2 yourkeyword/tagname/MyParameter`

If the path you entered represents an existing list of links, you will be redirected. Where you get redirected to is entirely dependent on the _behavior_ set on that keyword/list. If the path you entered was for a nonexistent keyword or the input was wrong in some way, you should be sent to the list page for that keyword with an error message, if necessary.
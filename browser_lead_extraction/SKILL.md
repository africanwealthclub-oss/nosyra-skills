# Browser lead extraction

## Confirm the method

- Confirm the search terms, the fields to extract and whether the user wants extraction only or research as well.

- Confirm the scraper the user named, the browser session to use and one CSV per term or one combined file.

- Confirm the page rule the user set, such as stay on the same results page and click Next through the pages.

- Do not open a new page or tab for each result when the user asked to stay on the same page.

## Verify the scraper first

- Open the first search results page in the browser session the user named.

- Look for the scraper panel and its Start crawling control in that session before you start the batch.

- If the panel is not visible in the session you control, stop and tell the user at once.

- Ask the user to run the batch in the browser where the extension is visible, or confirm a different method.

- Do not substitute manual paging or a different tool without the user agreeing to the change.

## Scrape every page before download

- Click Start crawling on the first page and watch the scraper data change as results load.

- Click Next on the same page to move to the next results page and let the scraper collect the new rows.

- Repeat Start crawling and Next until the last page for the term, and record the page count as you go.

- Scrape all pages for the term before you download any CSV for that term.

- Keep extraction only when the user said extraction only, and do not research or open business pages for extra detail.

- Repeat the same steps for each search term in order, and keep one CSV per term when the user asked for that.

## Deliver the files

- Download the CSV for a term only after all its pages are scraped.

- Check each CSV opens and holds the expected fields before you send it.

- Report each term with its lead count, page count and CSV name.

- Report any term that stalled, any page the scraper could not reach and any method change you made.

- If the scraper could not run in your session, say so plainly and state what you collected instead and what is still missing.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Google](https://www.google.com/) for search results pages. Carry the exact search term into `browser.browse` and verify the scraper panel, the results count and the Next control on the page.

## Alternatives for better results

- Run the batch in the user browser where the extension is visible when your browser session cannot show the scraper panel.

- Use `muse.connector_search` to find a structured lookup connector when the user agrees to change method, and label the result as a different source.

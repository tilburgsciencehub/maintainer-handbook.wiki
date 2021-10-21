# Checklist for Reviewing New Content

Follow this checklist to assess whether a new Pull Request can be approved and merged. Request changes if any of the following criteria is not met.

- [ ] Did it pass Netlify checks for automatic merge?
- [ ] Did they provide a unique, concise and clear title?
- [ ] Did they provide a clear and concise meta description of around 50-160 characters and with enough "hot" keywords in it for SEO purposes?
- [ ] Did they provide enough keywords for the search to function properly and efficiently?
- [ ] Did they provide at least one alias for quick sharing that is unique on the website?
- [ ] Did they provide meaningful titles for their sections (e.g., not generic "Overview" ones) using the correct Markdown formatting and avoiding first-level titles (i.e., #Title)?
- [ ] Did they wrap their code into a codeblock with correct syntax highlighting?
- [ ] Did they use the available shortcodes to highlight tips, warnings, examples, and summaries?
- [ ] Is the content concise, well structured, and easy to understand?
- [ ] Did they follow all of [our writing style guidelines](https://tilburgsciencehub.com/contribute/style-guidelines)?

Only for multi-page tutorials:
- [ ] Did they provide the correct folder structure, including an `_index.md` file with `title` and `indexPage` (that is, the first "real" page of the tutorial) in its front matter?
- [ ] Did they provide unique and meaningful titles, descriptions, keywords, and aliases **for each tutorial page**?
- [ ] Did they include the required `type` and `tutorialtitle` fields in the front matter of each page?
- [ ] Didd they include the required `indexexclude: true` on every page **except the first one**?

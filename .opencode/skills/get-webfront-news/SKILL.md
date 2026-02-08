---
name: get-webfront-news
description: Fetches latest frontend news from RSS feeds (Frontend Focus, JavaScript Weekly, React Status), translates to Chinese, and saves to markdown files organized in date-based directories (e.g., "2026年2月8日/"). Includes caching to avoid re-fetching existing news. Use when user requests fetching frontend news, translating newsletters, or staying updated with React/JavaScript developments.
license: MIT
metadata:
  author: leolord
  version: "1.0"
compatibility: Requires webfetch tool for RSS access and write tool for file output
allowed-tools: webfetch write read
---

# Get Web Frontend News

This skill fetches the latest news from popular frontend technology newsletters, translates the content to Chinese, and saves it to markdown files.

## Supported RSS Feeds

- **Frontend Focus**: https://cprss.s3.amazonaws.com/frontendfoc.us.xml
- **JavaScript Weekly**: https://cprss.s3.amazonaws.com/javascriptweekly.com.xml
- **React Status**: https://cprss.s3.amazonaws.com/react.statuscode.com.xml

## How to Use

### Date-based Directory Structure

All news files are organized in date-formatted directories using Chinese date format:
- Example: `2026年2月8日/`
- Format pattern: `YYYY年M月D日/`

### Fetch a specific newsletter

When user requests news from a specific source:

1. **Determine the current date** in Chinese format (e.g., "2026年2月8日")
2. **Check if directory exists**:
   - Use `read` tool with the directory path to check existence
   - If directory doesn't exist, it will be created when writing files
3. **Check if file already exists** in that date directory:
   - Frontend Focus → `2026年2月8日/frontendfoc.md`
   - JavaScript Weekly → `2026年2月8日/javascriptweekly.md`
   - React Status → `2026年2月8日/react-statuscode.md`
   - **If file exists**: Skip fetching and inform user that today's news is already saved
   - **If file doesn't exist**: Proceed to fetch
4. Fetch the RSS feed using `webfetch` with format `text`
5. Parse the XML content to extract the latest item
6. Extract title, link, description, and publication date
7. Translate the content to Chinese
8. Write the translated content to a markdown file in the date directory:
    - Frontend Focus → `2026年2月8日/frontendfoc.md`
    - JavaScript Weekly → `2026年2月8日/javascriptweekly.md`
    - React Status → `2026年2月8日/react-statuscode.md`

### Fetch all newsletters

When user requests "all" or "latest" news:

1. **Determine the current date** in Chinese format (e.g., "2026年2月8日")
2. **Check if date directory exists** for current date
3. **For each RSS feed**:
   - Check if the corresponding markdown file already exists in the date directory
   - If file exists: Skip and note which newsletters are already cached
   - If file doesn't exist: Fetch, translate, and save to the date directory
4. Confirm completion with user, showing which newsletters were fetched and which were skipped

## Output Format

The markdown file should follow this structure:

```markdown
# [Newsletter Name] - #[Issue Number]

## 日期
[Translated Date in Chinese format, e.g., 2026年2月4日]

## 主要内容

### [Section Title]
[Translated content with original links preserved]

- Author Name

## 原始链接
[在网页上阅读](Link)
```

## Translation Guidelines

- Translate titles, section headers, and descriptive text to Chinese
- Keep code blocks, URLs, and technical terms in original English
- Preserve emoji icons for visual appeal
- Maintain the original structure and hierarchy
- Keep author names in original form
- Translate date to Chinese format (e.g., "2026年2月4日")

## RSS Parsing

The RSS XML structure typically contains:

```xml
<rss>
  <channel>
    <item>
      <title>Issue Title</title>
      <link>https://example.com/issues/123</link>
      <description>HTML content with tables</description>
      <pubDate>Wed, 4 Feb 2026 00:00:00 +0000</pubDate>
      <guid>https://example.com/issues/123</guid>
    </item>
  </channel>
</rss>
```

Extract the first (latest) `<item>` element for the most recent issue.

## Example Workflow

```bash
# Step 1: Determine current date (example: 2026年2月8日)
# Step 2: Check if file already exists
read filePath="2026年2月8日/frontendfoc.md"

# Step 3: If file doesn't exist, fetch the RSS feed
webfetch format=text url=https://cprss.s3.amazonaws.com/frontendfoc.us.xml

# Step 4: Parse XML and extract content
# Step 5: Translate to Chinese

# Step 6: Write to file in date directory
# The directory will be automatically created
write content="[Translated Content]" filePath="2026年2月8日/frontendfoc.md"
```

### Directory Structure Example

```
get-webfront-news/
├── SKILL.md
└── 2026年2月8日/
    ├── frontendfoc.md
    ├── javascriptweekly.md
    └── react-statuscode.md
```

## Edge Cases

- **File already exists**: If the markdown file for a newsletter already exists in the current date directory, skip fetching and inform the user the news is already cached
- **RSS feed unreachable**: If RSS feed is unreachable, inform the user and try alternative feeds
- **Content truncated**: If content is heavily truncated due to RSS limits, mention this to user
- **HTML structure**: Preserve HTML tables and structure in the original format
- **Encoding**: Handle special characters and encoding properly
- **Date handling**: Ensure consistent Chinese date format across all directories (e.g., "2026年2月8日", not "2026年02月08日")

## Caching Behavior

This skill implements a simple caching mechanism based on date:
- Each day's news is stored in a unique date directory
- If news for a specific newsletter and date already exists, it is not re-fetched
- This prevents duplicate fetches and saves network bandwidth
- Users can manually delete files if they want to re-fetch a day's news

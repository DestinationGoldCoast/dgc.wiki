There are built in hooks to help with the seperation of view and functionality. A hook allows you to 'hook' a function to a location in the html. This can be done with the [add_action()](https://developer.wordpress.org/reference/functions/add_action/) function.

If you would like a visual representation of the locations of the hooks, install the [hook-tester](https://github.com/DestinationGoldCoast/hook-tester) plugin.

## Header
* hook_before_html
	* After the opening `<body>` tag.
	* File: header.php
* hook_before_header
	* Before the opening `<header>` tag.
	* File: header.php
* hook_top_header
	* After the opening `<header>` tag.
	* File: header.php
* hook_bottom_header
	* Before the closing `</header>` tag.
	* File: header.php
* hook_after_header
	* After the closing `</header>` tag.
	* File: header.php
* hook_before_content
	* Before the opening `<div id="content">` tag.
	* File: header.php
* hook_top_content
	* After the opening `<div id="content">` tag.
	* File: header.php

## Content
### Page / Post Main
* hook_before_page_main
	* Before the opening `<main>` tag.
	* File: 404.php, archive.php, index.php, page.php, page_sidebar_left.php, page_sidebar_right.php, single.php
* hook_top_page_main
	* After the opening `<main>` tag.
	* File: 404.php, archive.php, index.php, page.php, page_sidebar_left.php, page_sidebar_right.php, single.php
* hook_bottom_page_main
	* Before the closing `<main>` tag.
	* File: 404.php, archive.php, index.php, page.php, page_sidebar_left.php, page_sidebar_right.php, single.php
* hook_after_page_main
	* After the closing `<main>` tag.
	* File: 404.php, archive.php, index.php, page.php, page_sidebar_left.php, page_sidebar_right.php, single.php

### Page / Post Header Title
* hook_before_page_header
	* Before the opening `<header>` tag that wraps a page title.
	* File:  404.php, archive.php, content.php, content-none.php, content-page.php, content-search.php, index.php, search.php
* hook_top_page_header
	* After the opening `<header>` tag that wraps a page title.
	* File:  404.php, archive.php, content.php, content-none.php, content-page.php, content-search.php, index.php, search.php
* hook_bottom_page_header
	* Before the closing `</header>` tag that wraps a page title.
	* File:  404.php, archive.php, content.php, content-none.php, content-page.php, content-search.php, index.php, search.php
* hook_after_page_header
	* After the closing `</header>` tag that wraps a page title.
	* File:  404.php, archive.php, content.php, content-none.php, content-page.php, content-search.php, index.php, search.php

### Page / Post (Entry) Footer
* hook_before_page_footer
	* Before the opening `<footer>` tag.
	* File: content.php, content-page.php
* hook_top_page_footer
	* After the opening `<footer>` tag.
	* File: content.php
* hook_bottom_page_footer
	* Before the closing `</footer>` tag.
	* File: content.php
* hook_after_page_footer
	* After the closing `<footer>` tag.
	* File: content.php

## Sidebar / Aside
* hook_before_aside
	* Before the opening `<aside>` tag.
	* File: sidebar.php
* hook_top_aside
	* After the opening `<aside>` tag.
	* File: sidebar.php
* hook_bottom_aside
	* Before the closing `</aside>` tag.
	* File: sidebar.php
* hook_after_aside
	* After the closing `</aside>` tag.
	* File: sidebar.php

## Footer
* hook_bottom_content
	* Before the closing id="content" `</div>` tag.
	* File: footer.php
* hook_after_content
	* After the closing id="content" `</div>` tag.
	* File: footer.php
* hook_before_footer
	* Before opening `<footer>` tag.
	* File: footer.php
* hook_top_footer
	* After opening `<footer>` tag.
	* File: footer.php
* hook_bottom_footer
	* Before closing `</footer>` tag.
	* File: footer.php
* hook_after_footer
	* After closing `</footer>` tag.
	* File: footer.php
* hook_after_html
	* Before the closing `</body>` tag.
	* File: footer.php
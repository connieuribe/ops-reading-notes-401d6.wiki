# Automated AppSec with ZAP
[Getting Started with Zed Attack Proxy](https://www.zaproxy.org/getting-started/)

1. What are the three common stages of the Penetration Testing process and what tasks are performed at each one?
- "Explore – The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.
- Attack – The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.
- Report – The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation." 
2. Explain a “main-in-the-middle proxy” in non-technical terms.
- "It stands between the tester’s browser and the web application so that it can intercept and inspect messages sent between browser and web application, modify the contents if needed, and then forward those packets on to the destination. "
3. What are the 2 spiders available for use in ZAP?
- crawling and scraping
4. What situations are they best suited for?
- "Breadth-First Spider: A breadth-first spider, also known as a broad spider or wide spider, is designed to explore a website or web application by following links starting from a given starting point. It systematically visits all the links on a page before moving on to the next level of pages. This type of spider ensures comprehensive coverage of the website by exploring all accessible pages and their links before going deeper.

Depth-First Spider: A depth-first spider, also known as a focused spider or narrow spider, takes a different approach compared to the breadth-first spider. It starts from a given starting point and explores the first link it encounters, then proceeds to explore subsequent links on each page it visits. It continues this process, going deeper into the website's structure before considering other links on a page. The depth-first spider is useful when the primary objective is to delve deeply into specific areas of a website or focus on specific content." [source](https://chat.openai.com/share/06993711-5001-41ce-a8a1-671c279ac323)
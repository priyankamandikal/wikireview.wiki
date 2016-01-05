<h2>Project Schedule</h2>
Here I 'll lay down the milestones involved in order to complete this project.
<ol>
	<li>Create a simple WSGI interface for handling reviewer logins.</li>
	<li>Create a data scraper for getting a few sample articles from the XML dump for analysis purposes.</li>
	<li>Modify the wikiwho code for extracting revision dates for every word in an article.</li>
	<li>Use the mediawiki API to find contributions from Wiki student editors. This is mainly because these edits may have to be assigned a higher score for review.</li>
	<li>Develop a ranking algorithm that assigns a score to each word based on age, context and contributor (in case of a student). Rank the words according to this score and extract out the top words/paragraphs for review based on a minimum threshold. Store this in database1.</li>
	<li>Develop an algorithm for tagging unclear/long passages. Store this in database2.</li>
	<li>Present the above two database contents to reviewers. Implement a voting scheme for deciding whether to finally implement changes.</li>
	<li>Test the codebase rigorously using all possible test cases.</li>
</ol>
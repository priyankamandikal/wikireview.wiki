<h2><span id="Getting_Started_:_Running_the_wikiwho_code_on_your_local_PC" class="mw-headline">Getting Started : Running the wikiwho code on your local PC</span></h2>
<h4>All the instructions on this page are for running the code in Ubuntu.</h4>
<ol>
	<li>Make sure you have a running version of Python 3 on your computer.</li>
	<li>Install mediawiki utilities by running the following command in your terminal:
<pre> pip install mediawiki-utilities</pre>
as outlined in this site <a class="external free" href="http://pythonhosted.org/mediawiki-utilities/" rel="nofollow">http://pythonhosted.org/mediawiki-utilities/</a></li>
	<li>Download the following two repositories and unzip them into a single folder.
<a class="external free" href="https://github.com/mediawiki-utilities/python-mediawiki-utilities" rel="nofollow">https://github.com/mediawiki-utilities/python-mediawiki-utilities</a>
<a class="external free" href="https://github.com/maribelacosta/wikiwho/tree/python3" rel="nofollow">https://github.com/maribelacosta/wikiwho/tree/python3</a></li>
	<li>Download the xml dump of any wiki article of your choice into the same folder. e.g. <a class="external free" href="https://en.wikipedia.org/wiki/Special:Export/Train">https://en.wikipedia.org/wiki/Special:Export/Train</a></li>
	<li>Run the Wikiwhorelationships.py file using the following command to get the authorship for all tokens having a particular revision id (686845449 in the train.xml case)
<pre>python3 WikiwhoRelationships.py -i train.xml -o a -r 686845449</pre>
</li>
	<li>You can use the following command to get the edit interactions of every revision to every other revision up to rev id 686845449:
<pre>python3 WikiwhoRelationships.py -i train.xml -o r -r 686845449</pre>
</li>
	<li>The next step would be to get this code running in PythonAnywhere.</li>
</ol>
<h2>Deploying wikiwho code onto PythonAnywhere</h2>
<ol>
	<li>Create an account on PythonAnywhere.  <a href="https://www.pythonanywhere.com" target="_blank">https://www.pythonanywhere.com</a></li>
	<li>In your local PC, first zip the running code.</li>
	<li>In PythonAnywhere, navigate to the 'Files' tab and upload this zipped directory.</li>
	<li>Open a new bash console and unzip this folder using the appropriate command depending on the zip type. e.g.
<pre>tar -xzvf file.tar.gz</pre>
</li>
	<li>Now you can cd into the directory and follow steps 5 and 6 above.</li>
</ol>

<div id="mw-content-text" lang="en" dir="ltr" class="mw-content-ltr"><table id="toc" class="toc"><tr><td><div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Introduction"><span class="tocnumber">1</span> <span class="toctext">Introduction</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#Installation"><span class="tocnumber">2</span> <span class="toctext">Installation</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="#Updating"><span class="tocnumber">3</span> <span class="toctext">Updating</span></a></li>
<li class="toclevel-1 tocsection-4"><a href="#General_Features_and_notes"><span class="tocnumber">4</span> <span class="toctext">General Features and notes</span></a>
<ul>
<li class="toclevel-2 tocsection-5"><a href="#Common_options"><span class="tocnumber">4.1</span> <span class="toctext">Common options</span></a></li>
<li class="toclevel-2 tocsection-6"><a href="#Uncompressed_BCF_streams"><span class="tocnumber">4.2</span> <span class="toctext">Uncompressed BCF streams</span></a></li>
</ul>
</td></tr></table>
<h1> <span class="mw-headline" id="Introduction"> Introduction </span></h1>
<p>vt is a variant tool set that discovers short variants from Next Generation Sequencing data.
</p>
<h1> <span class="mw-headline" id="Installation"> Installation </span></h1>
<p>The source files are housed in github.  <a rel="nofollow" class="external text" href="https://github.com/samtools/htslib">htslib</a> is 
used and a copy of a developmental freeze is stored as part of the vt repository to 
ensure compatibility.
</p><p>To install, perform the following steps:
</p>
<pre> #this will create a directory named vt in the directory you cloned the repository
 1. git clone <a rel="nofollow" class="external free" href="https://github.com/atks/vt.git">https://github.com/atks/vt.git</a>  <br>
 #change directory to vt
 2. cd vt <br>
 #run make, note that compilers need to support the c++0x standard 
 3. make <br>
 #you can test the build
 4. make test
</pre>
<p>Building has been tested on Linux and Mac systems on gcc 4.8.1 and clang 3.4. <br>
Some features of C++11 is used, thus there is a need for newer versions of gcc and clang.
</p>
<h1> <span class="mw-headline" id="Updating"> Updating </span></h1>
<p>vt is currently under heavy development, you will probably need to update often.
</p>
<pre> #remove all object files
 #you need to do this as source files as the static libraries might have changed and need to be removed.
 1. make clean <br>
 #update source files
 2. git pull <br>
 #compile and link, the -j option tells Makefile to run up to 40 independent commands in parallel
 3. make -j 40
</pre>
<h1> <span class="mw-headline" id="General_Features_and_notes"> General Features and notes </span></h1>
<h2> <span class="mw-headline" id="Common_options"> Common options </span></h2>
<pre>   -i   multiple intervals in &lt;seq&gt;:&lt;start&gt;-&lt;end&gt; format delimited by commas.
</pre>
<pre>   -I   multiple intervals in &lt;seq&gt;:&lt;start&gt;-&lt;end&gt; format listed in a text file line by line.
</pre>
<pre>   -o   defines the out file which and has the STDOUT set as the default.
        vt recognizes the appropriate output by file extension.
        &lt;name&gt;.vcf     - uncompressed VCF
        &lt;name&gt;.vcf.gz  - compressed VCF
        &lt;name&gt;.bcf     - BCF
        You may modify the STDOUT to output the binary version of the format.  Uncompressed
        VCF and BCF streams are indicated by - and + respectively.  
</pre>
<pre>   -f  filter expression
</pre>
<pre>   -s  sequential region selection as opposed to random access of regions specified by the i option.
       This is useful when you want to select many close-by regions, while the -i option works,
       it is less efficient and also selects a variant multiple times if it overlaps 2 regions.  This 
       option iterates through the variants in the file sequentially and checks for overlap with the 
       bed file given.
</pre>

	<h2>Navigation menu</h2>
	<div id="p-cactions" class="portlet" role="navigation">
		<h3>Navigation</h3>
		<div class='pBody'>
			<ul>
				<li id="n-mainpage-description"><a href="/wiki/Main_Page" title="Visit the main page [z]" accesskey="z">Main page</a></li>
				<li id="n-portal"><a href="/wiki/Genome_Analysis_Wiki:Community_portal" title="About the project, what you can do, where to find things">Community portal</a></li>
				<li id="n-currentevents"><a href="/wiki/Genome_Analysis_Wiki:Current_events" title="Find background information on current events">Current events</a></li>
				<li id="n-recentchanges"><a href="/wiki/Special:RecentChanges" title="A list of recent changes in the wiki [r]" accesskey="r">Recent changes</a></li>
				<li id="n-randompage"><a href="/wiki/Special:Random" title="Load a random page [x]" accesskey="x">Random page</a></li>
				<li id="n-help"><a href="/wiki/Help:Contents" title="The place to find out">Help</a></li>
			</ul>
		</div>
	</div>

</div>
<script>if(window.mw){
mw.loader.state({"site":"loading","user":"missing","user.groups":"ready"});
}</script>
<script>if(window.mw){
mw.loader.load(["mediawiki.action.view.postEdit","mediawiki.user","mediawiki.page.ready","mediawiki.searchSuggest","mediawiki.hidpi"], null, true);
}</script>
<script src="/w/extensions/CalendarList/js/behavior.js?303"></script>
<script src="/w/extensions/CalendarList/js/jquery.cookie.js?303"></script>
<script src="http://genome.sph.umich.edu/w/load.php?debug=false&amp;lang=en&amp;modules=site&amp;only=scripts&amp;skin=monobook&amp;*"></script>
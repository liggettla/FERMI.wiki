<div id="mw-content-text" lang="en" dir="ltr" class="mw-content-ltr"><table id="toc" class="toc"><tr><td><div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#CommonInputs"><span class="tocnumber">1</span> <span class="toctext">Common Inputs</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#RunExamples"><span class="tocnumber">2</span> <span class="toctext">Run Examples</span></a></li>
</ul>
</td></tr></table>
<h1> <span class="mw-headline" id="CommonInputs">Common Inputs</span></h1>
<p>
FERMI depends on Python 2.x, and following installation of other dependencies can be run in a number of different ways.
</p>
<h3>
Most Common Parameters
</h3>
<p>
There are a number of parameters that can be modified to produce results differing from those used for publication. The parameters used for publication are explained here.
</p>
<p>
Estimating a sequencing error rate is controlled by the '-e' flag, and will be output in a text file following a complete run.
<pre>-e</pre> 
</p>
<p>
Base substitution will replace any bases that do not meet filter parameters with and 'x'. This will allow an attempt to be made to align and call variants on a consensus read, and is called using '-x'. Without base substitutions being made, if a set of reads do not pass filters in some way, the information will be entirely discarded and no consensus read will be produced.
<pre>-x</pre>
</p>
<p>
Duplex collapsing is the process of aligning Read1 and Read2 to each other to find any differencing nucleotide calls. This will largely eliminate any sequencing errors, and is controlled using two flags -w will trigger duplex collapsing calculations to made but is not sufficient to affect the output consensus reads. This can be useful as a control for what consensus reads will look like if processed in the Duplex collapsed manner but will still contain all sequencing errors that would have otherwise been corrected. The -j flag will trigger the elimination of any sequencing errors that are mismatched between Read1 and Read2. Consensus reads derived using both the -j and -w flags can be compared to those created using just the -w flag to give the user an understanding of the number of variants being eliminated by duplex correction.
<pre>-wj</pre>
</p>
<p>
Sequence length is controlled by the '-q' flag. This flag determines the output size of the consensus derivation, and cannot be larger than the raw sequencing read lengths.
<pre>-q 150</pre>
</p>
<p>
The number of non-matching bases found between two Unique Molecular Identifier barcodes that is permitted to still call the barcodes as the same is controlled by the '-u' flag. Barcodes include the two UMIs and the first 5 bases of intervening sequence. The larger the number passed here, the more likely two different captures will be called as the same.
<pre>-u 1</pre>
</p>
<p>
The '-v' flag controls the variant threshold, or the minimum percent of supporting reads within a given capture that must support a base call for it to be called as valid. The number passed must be greater than 0.5.
<pre>-v 0.55</pre>
<p>
<p>
The '-r' flag indicates the minimum number of sequencing reads supporting a given capture for it to be collapsed into a consensus read. Poorly sequenced captures can be recovered with lower values passed here, but doing so may reduce the quality of variant allele frequency calculations as extra sequences are called as independent captures, when in reality they were not.
<pre>-r 5</pre>
<p>
<p>
The '-f' flag denotes the number of captures that contain a particular variant for it to be considered as real. Increased numbers here will give greater confidence in the output variants, but may unnecessarily eliminate rare variants that were true signal.
<pre>-f 1</pre>
<p>
<h1> <span class="mw-headline" id="RunExamples">Run Examples</span></h1>
<h3>
Run Without Alignment
</h3>
<p>
It may be helpful to just take input fastq files and collapse them into consensus reads without aligning to a reference genome and calling variants. Doing this will yield files in fastq format containing consensus reads. This is controlled by the '-a' flag.
<pre>
getInput -a -ex -wj -q 120 -u 1 -v 0.55 -r 5 -f 1 -i /inputDir -o /outputDir -b 'freebayes' -y '/dir/hg19.fa' -n 'Experimental writeup.'
</pre>
<h3>
Run on Cluster With Minimal Output
</h3>
<p>
Make sure that a 'clusterSubmit.sh' file has first been created; if not there is a section explaining how to do this. Then '-c' is used to submit to a computing cluster. The '-z' flag will then eliminate most space-consuming files, and leave behind only those that are likely to be the most necessary
<pre>
getInput -ca -ex -wj -q 120 -u 1 -v 0.55 -r 5 -f 1 -i /inputDir -o /outputDir -b 'freebayes' -y '/dir/hg19.fa' -n 'Experimental writeup.'
</pre>
</p>
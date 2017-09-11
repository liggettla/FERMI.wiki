
<div id="mw-content-text" lang="en" dir="ltr" class="mw-content-ltr"><table id="toc" class="toc"><tr><td><div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Introduction"><span class="tocnumber">1</span> <span class="toctext">Introduction</span></a></li>
<li class="toclevel-1 tocsection-1"><a href="#Creation"><span class="tocnumber">1</span> <span class="toctext">Creation of Submit File</span></a></li>
</ul>
</td></tr></table>
<h1> <span class="mw-headline" id="Introduction"> Introduction </span></h1>
<p>
If submitting to a cluster, this can be incorporated by creating a new file to handle the submission. Testing has been done on a Platform LSF Platform HPC Workgroup Manager.
</p>
<h1> <span class="mw-headline" id="Creation"> Creating Submit File </span></h1>
<p>
By default if the `-c` flag is passed, `fermi` will look for a file called `clusterSubmit.sh` in the `/main` directory. `clusterSubmit.sh` should just include the necessary code to submit `main.py` to the necessary computing cluster.
</p>
<h3>
Sample Submit File
</h3>
<p>
For Platform LSF, the following file should be created in the `/main` directory. Required memory (shown set to 50GB) will depend on input sample sizes. Often this is not limited by the computing cluster and does not need to be specified. If specified the allocated memory must be sufficient to process the input sample however, and must be increased as necessary. It is not necessary to specify output logs and error logs, but can be useful for troubleshooting and job monitoring.
</p>
<pre>
#BSUB -J FERMI
#BSUB -R "span[hosts=1]"
#BSUB -n 1
#BSUB -R "rusage[mem=50]"
#BSUB -o /dir/logs/output.%J -e /dir/logs/error.%J job01

python main.py
</pre>
<h3>
Example Cluster Run Command
</h3>
<p>
After creating necessary `clusterSubmit.sh` file, FERMI can be run on a computing cluster by including the `-c` flag as in the following example.
</p>
<pre>
getInput -c -ex -wj -q 120 -u 1 -v 0.55 -r 5 -f 1 -i /inputDir -o /outputDir -b 'freebayes' -y '/dir/hg19.fa' -n 'Experimental writeup.'
</pre>
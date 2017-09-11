
<div id="mw-content-text" lang="en" dir="ltr" class="mw-content-ltr"><table id="toc" class="toc"><tr><td><div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Introduction"><span class="tocnumber">1</span> <span class="toctext">Introduction</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#Installation"><span class="tocnumber">2</span> <span class="toctext">Installation</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="#Updating"><span class="tocnumber">3</span> <span class="toctext">Updating</span></a></li>
<li class="toclevel-1 tocsection-4"><a href="#Usage"><span class="tocnumber">4</span> <span class="toctext">Usage</span></a>
<ul>
<li class="toclevel-2 tocsection-5"><a href="#Common_options"><span class="tocnumber">4.1</span> <span class="toctext">Common options</span></a></li>
</ul>
</td></tr></table>
<h1> <span class="mw-headline" id="Introduction"> Introduction </span></h1>
<p>
FERMI is used to identify mutations at an extremely rare frequency. FERMI contains set of tools to analyze unique molecular identifier (UMI) tagged, amplicon captured, genomic DNA sequence data. Tools are included both for rapid identification of variants within amplicon sequencing, and for further analysis of patterns and trends within the identified variant pool.
</p>
<h1> <span class="mw-headline" id="Installation"> Installation </span></h1>
<p>
There are two ideal methods of installation, manually downloading the program or cloning the code from github. If you are unfamiliar with github, it is recommended that you manually download the zipped files and install according to the first method. However, if you already have Anaconda you can just import the conda environment file.
</p>
<h3>
Anaconda Already Installed
</h3>
<pre>
1. Download FERMI <a href="https://github.com/liggettla/FERMI/archive/master.zip">here</a>.
2. unzip FERMI-master.zip
3. cd FERMI-master/install
4. conda env create -f fermi.yml
5. source activate fermi
6. cd FERMI-master/main
7. fermi
</pre>
<h3>
Manual Download Method: Linux
</h3>
<pre>
1. Download FERMI <a href="https://github.com/liggettla/FERMI/archive/master.zip">here</a>.
2. unzip FERMI-master.zip
3. cd FERMI-master/install
4. chmod +x install
5. ./install
6. source activate fermi
7. cd FERMI-master/main
8. fermi
</pre>
<p>
Installation has been tested on Linux, but should also work on macOS.
</p>
<h3>
Manual Download Method: Windows
</h3>
<p>
This is untested. Time permitting I will try and port everything to Windows.
</p>
<h3>
Cloning From GitHub: Linux
</h3>
<pre>
1. git clone https://github.com/liggettla/FERMI
2. cd FERMI/install
3. cd FERMI-master/install
4. chmod +x install
5. ./install
6. source activate fermi
7. cd FERMI-master/main
8. fermi
</pre>
<h1> <span class="mw-headline" id="Updating"> Updating </span></h1>
<p>
FERMI will continue to be updated. To update if using the Manual Install Method, simply redo all the installation steps.
</p>
<h3>
Updating If Installed From GitHub
</h3>
<pre>
1. cd FERMI
2. git pull
</pre>
<p>
This should typically be enough to update FERMI, but occasionally I may add a new dependency through Anaconda. If errors are encountered simply reinstall in the same way originally installed.
</p>
<h1> <span class="mw-headline" id="Usage"> Usage </span></h1>
<p>
Most of this information can be accessed by running: <pre>./fermi -h</pre>
</p>
<p>
FERMI must be run with a few required input flags. Below is an example of the minimum required input.
<pre>
fermi -i /inputDirectory -o .outputDirectory -b 'freebayes' -y '/referenceGenome.fa'
</pre>
<br>
1. The input directory should contain unzipped paired end fastq files.
</br>
<br>
2. The output directory can be any directory that can be written to with your given permissions.
</br>
<br>
3. The -b flag specifies the command to be used to run the variant caller freebayes. If you don't have a different freebayes or other aligner you would like to use 'freebayes' will use the one installed automatically during the install process.
</br>
<br>
4. No reference genome is included with this pipeline by default. All testing was done with hg19 downloaded from the <a href="http://hgdownload.cse.ucsc.edu/downloads.html#human">UCSC Genome Browser</a>, but other reference genomes should work just fine.
</br>
</p>
<h2> <span class="mw-headline" id="Common_options"> Common options </span></h2>
<pre>
  -h, --help            show this help message and exit
</pre>
<pre>
  --nfo NFO, -n NFO     Info writeup about a particular run that will be
                        output in the run directory.
</pre>
<pre>
  --largefiles, -l      Outputs all generated fastq files generated during
                        analysis.
</pre>
<pre>
  --avoidalign, -a      Only runs through initial analysis of input fastq
                        files, and does not align to reference or call
                        variants.
</pre>
<pre>
  --outdir OUTDIR, -o OUTDIR
                        Specifies output directory where all analysis files
                        will be written.
</pre>
<pre>
  --indir INDIR, -i INDIR
                        Specifies the input directory that contains the fastq
                        files to be analyzed.
</pre>
<pre>
  --single, -s          Only process a single set of paired end reads.
</pre>
<pre>
  --prevdict PREVDICT, -p PREVDICT
                        Specify a previously output pickle file containing
                        collapsed fastq data as an input instead of raw fastq
                        files.
</pre>
<pre>
  --umimismatch UMIMISMATCH, -u UMIMISMATCH
                        Specify the number of mismatches allowed in a UMI pair
                        to still consider as the same UMI.
</pre>
<pre>
  --varthresh VARTHRESH, -v VARTHRESH
                        Specify the percentage of reads that must contain a
                        particular base for that base to be used in the final
                        consensus read.
</pre>
<pre>
  --readsupport READSUPPORT, -r READSUPPORT
                        Specifies the number of reads that must have a given
                        UMI sequence in order to be binned as a true capture
                        event, and not be thrown out.
</pre>
<pre>
  --clustersubmit, -c   Submit run to cluster computing rather than running
                        locally.
</pre>
<pre>
  --filterao FILTERAO, -f FILTERAO
                        Specifies the AO cuttoff for reported variants, where
                        -f 5 would eliminate all variants that are seen 5
                        times or less. Default == 5.
</pre>
<pre>
  --dpfilter DPFILTER, -d DPFILTER
                        Read depth elimination threshold. If specified as -d
                        500 only variants found in a locus read greater than
                        500 times will be reported. Default == 500.
</pre>
<pre>
  --freebayes FREEBAYES, -b FREEBAYES
                        Location of freebayes in the format of /dir/freebayes
</pre>
<pre>
  --errorrate, -e       Overall pcr amplification + sequencing error rates
                        will be estimated and returned.
</pre>
<pre>
  --readLength READLENGTH, -q READLENGTH
                        Manually set the read length. If this is not set,
                        length will be automatically set as the number of
                        bases found between the two UMI sequences.
</pre>
<pre>
  --badBaseSubstitute, -x
                        This flag will trigger replacement of bad bases with N
                        instead of invalidating an entire capture.
</pre>
<pre>
  --reference REFERENCE, -y REFERENCE
                        Set the location of the human reference genome hg19.fa
                        and supporting files.
</pre>
<pre>
  --duplexcollapse, -w  This will run duplex collapsing instead of the
                        original collapsing that treats two complementary
                        strands as different captures.
</pre>
<pre>
  --minimaloutput, -z   This will suppress the output of most files, and only
                        include the final vcf files and some of the info
                        files.
</pre>
<pre>
  --getsamplesautomatically, -g
                        This will try and automatically grab and sort all
                        files in a specified input directory so they dont need
                        to be manually specified. Samples should fit the
                        pattern x1.fastq (r1) and x2.fastq (r2) where x can be
                        any string.
</pre>
<pre>
  --realvsmock, -j      This flag will trigger elimination of potential errors
                        found by duplex sequencing, if duplex collapsing is
                        flagged without this flag, mock duplex sequencing will
                        be performed in order to compare with the effects of
                        eliminating potential errors.
</pre>
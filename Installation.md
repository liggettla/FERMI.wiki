<div id="mw-content-text" lang="en" dir="ltr" class="mw-content-ltr"><table id="toc" class="toc"><tr><td><div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Linux"><span class="tocnumber">1</span> <span class="toctext">Linux Installation</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#MacOS"><span class="tocnumber">2</span> <span class="toctext">MacOS Installation</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="#Windows"><span class="tocnumber">3</span> <span class="toctext">Windows Installation</span></a></li>
</ul>
</td></tr></table>
<h1> <span class="mw-headline" id="Linux"> Linux Installation </span></h1>
<p>
Dependencies can be automatically installed using Anaconda, and FERMI uses Python 2.x.
</p>
<h3>
Manual Setup
</h3>
<p>
Download FERMI <a href="https://github.com/liggettla/FERMI/archive/master.zip">here</a>.
<br>
Download Anaconda <a href="https://www.anaconda.com/download/">here</a>.
</br>
<pre>
1. chmod +x Anaconda*
2. ./Anaconda*
3. unzip FERMI-master.zip
4. cd FERMI-master/install
5. conda env create -f fermi.yml
6. source activate fermi
7. cd FERMI-master/main
8. chmod +x fermi
9. ./fermi
</pre>
</p>
<h3>
Automatic Setup
</h3>
<p>
This should work on 64-bit Linux.
<br>
Download FERMI <a href="https://github.com/liggettla/FERMI/archive/master.zip">here</a>.
</br>
<pre>
1. unzip FERMI-master.zip
2. cd FERMI-master/install
3. chmod +x install
4. ./install
5. cd FERMI-master/main
6. chmod +x fermi
7. source activate fermi
8. fermi
</pre>
</p>
<h1> <span class="mw-headline" id="MacOS"> MacOS Installation </span></h1>
<p>
Linux commands should work on MacOS, but I have not yet tested these.
</p>
<h1> <span class="mw-headline" id="Windows"> Windows Installation </span></h1>
<p>
Don't use Windows...
</p>
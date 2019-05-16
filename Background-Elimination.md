<div id="mw-content-text" lang="en" dir="ltr" class="mw-content-ltr"><table id="toc" class="toc"><tr><td><div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Introduction"><span class="tocnumber">1</span> <span class="toctext">Introduction</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#Parameters"><span class="tocnumber">2</span> <span class="toctext">Parameters</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="#Returns"><span class="tocnumber">3</span> <span class="toctext">Returns</span></a></li>
<li class="toclevel-1 tocsection-4"><a href="#Example"><span class="tocnumber">4</span> <span class="toctext">Example</span></a></li>
</ul>
</td></tr></table>
<h1> <span class="mw-headline" id="Introduction"> Introduction </span></h1>
<p>
The background observed in typical sample preparations made with FERMI is subtracted out from the data before making the final mutation calls. This subtraction process is explained here and the code is included in a script named `public_util.py` in the root directory.  

**Note:** A great deal of analysis has been performed as part of the associated manuscript. If somebody would like the code for some part of the analysis that I have not thought to include here please feel free to contact me or post an issue and I will try to include the relevant code.
</p>

<h1> <span class="mw-headline" id="Parameters"> Parameters </span></h1>
<p>
**identifyVars**(indiv, samples=False, cutoff=False, confLevel=0.99999, indir='sampleData', ref=False, suffix=False)

`**indiv** : str, default False`  
* Sample name from which trustworthy mutations are to be called. By default if FERMI created the file structure of `sample_1.fastq/onlyProbedRegions.vcf`, `sample_1` should work here.

`**samples** : list, default False`  
* All sample names that should be used to compute background signal. I have had the most success when using at least 5 samples to create a background.

`**cutoff** : float, default False`  
* All variants with a VAF below the cutoff value will be ignored.

`**confLevel** : float, default 0.9999999999`  
* This is the alpha fraction of the background distribution used to discriminate between putatively false or true variants. To be called as trustworthy, the VAF of a variant must be sufficiently above its computed background that it falls within this specified alpha fraction of the background distribution.

`**indir** : float, default sampleData`  
* This points to the location of the data files.

`**ref** : str, default '../ReferenceGenomes/hg19.fa'`  
* Point to hg19.fa, or a similarly formatted reference file that should be used.

`**suffix** : str, default '.fastq/onlyProbedRegions.vcf'`  
* By default, FERMI will output each sample with a naming scheme like `1_R1.fastq` as its own folder in which a number of different data files will exist. Typically the file `onlyProbedRegions.vcf` will be the most filtered of the files and therefore appropriate for use in calling trustworthy variants. By default `suffix` will refer to this file within the default file structure.
</p>

<h1> <span class="mw-headline" id="Returns"> Returns </span></h1>
<p>
`**var** : pandas DataFrame` 
* This is a pandas DataFrame of all variants in the given sample that are called as significantly above background.

`**ranges** : dictionary` 
* The upper and lower bounds of the VAFs for each nucleotide substitution at every observed genomic locus.

`**bkgd** : dictionary` 
* All of the raw background VAF data sorted by genomic location and nucleotide change.
</p>

<h1> <span class="mw-headline" id="Example"> Example </span></h1>

```
from collections import defaultdict

# variant counts
var_counts = {'Germline':[],'Somatic':[],'Sample':[]}

# final high confidence variants
all_vars = pd.DataFrame()

# confidence interval
conflevel = float('0.' + 10*'9')

# data location
sample_dir = '../sampleData/data'

# background sample names
background = ['1','2','3','4','5']

# experimental samples
samples = ['6','7','8','9','10']

for sample in samples:
    var, ranges, bkgd = identifyVars(sample, samples=background, confLevel=conflevel, indir=sample_dir)
    sigVars[sample] = var

    # append variant numbers
    var_counts['Germline'].append(len(var[var.VAF > 0.4]))
    var_counts['Somatic'].append(len(var[var.VAF < 0.4]))
    var_counts['Sample'].append(sample)
    
    # append all data
    var['Name'] = sample
    all_vars = all_vars.append(var, ignore_index=True)
    
var_counts = pd.DataFrame(var_counts)
```
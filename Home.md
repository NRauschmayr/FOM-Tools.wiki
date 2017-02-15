#  FOM Tools (Find Obsolete Memory)

## General information
FOM Tools provide utilities to Find Obsolete Memory. The aim is to find pages which move to swap and remain there. Such pages contain objects which are not used any longer by an application and as a consequence the memory has become obsolete and could be potentially released. When objects are allocated through external libraries, then often a clean up is performed by them in the end of an application's lifetime. Consequently, such objects will never be detected as a memory leak. However, FOM allows to detect these problematic memory allocations. The tools consist of three parts: 
   * preprocessing to evaluate the right memory limit for an application. The limit should be such that the application does not start thrashing.
   * monitoring utility to track page status and malloc calls 
   * postprocessing tools to map objects to swapped pages, to plot and merge the data and to make statistics

Requirements:
   * Numpy
   * Matplotlib (> version 1.2.0 for producing plots)
   * compiler with C++11 support
   * libunwind (and headers for compiling)
   * Cgroup (Memory/Freezer)
   * Python headers for compiling FOMTools module

What can be analyzed with FOM:
   * Which pages were in Swap, RAM or have never been loaded
   * Memory Utilization Patterns
   * Memory Hotspots
   * Time allocation profiles
   * How much of large datasets remains in Swap/RAM 
   * Which function made how many allocations
   * Which allocation was made by which function
   * Depth of stacktraces 

Workflow overview of FOM Tool:

<img src="https://twiki.cern.ch/twiki/pub/ITSDC/FomTool/workflow.png" width="450" height="300" border="0"/>

## Sourcecode and Installation
A compiler with c++11 support is needed. One can get it for instance 
```bash
source /afs/cern.ch/sw/lcg/external/gcc/4.9.1/x86_64-slc6-gcc48-opt/setup.sh
```
In order to compile FOMTools: 
```bash
git clone ssh://git@gitlab.cern.ch:7999/fom/FOM-tools.git
mkdir build
cd build
cmake -DCMAKE_CXX_COMPILER=$(which g++) -DCMAKE_C_COMPILER=$(which gcc) ../FOM-tools/ -DCMAKE_INSTALL_PREFIX=${PWD}/../install
make
make install
```
It is possible to instruct FOMTools to use glibc backtrace() instead of by defining **__DO_GNU_BACKTRACE__** during compilation.

If you install in non-system areas, you will need to extend your environment such as PATH, LD_LIBRARY_PATH and PYTHONPATH to point to relevant installation locations. 

The code is still under development and we are still working on some issues which we observed in certain testcases. So be aware that this version is right now a beta test version. If you encounter problems, then please let us know so that we can improve the tool.

## Preprocessing
If the memory limit is too low, the application will start thrashing and most of the time is spent in IO. FOM Tools provide a preprocessing script (located in <install_prefix>/bin/) to evaluate an appropriate memory limit. It can be used like the following:
```bash
Preprocessor.py --cgroup=test --min=1000M --max=2000M --steps=5 --binary="/usr/bin/python test.py"
```
It takes the following arguments:
   * cgroup: the name of the cgroup to which the process shall be assigned. It needs to have the permission of the user. The script will then create a subgroup FOM in this cgroup. 
   * max and min: maxmimum and minimum memory limit
   * steps: number of iterations. In this example memory will be limited to 1000M, 1200M, 1400M, 1600M, 1800M
   * binary: command to be executed as subprocess. It will inherit the environment from the parent shell.

The script measures in each step the number of pages written to the swapfile (swap out) and read into RAM (swap in) and compares this with the swap seen by the process. The following three scenarios were observed:
   1. Cumulative swap out similar to swap
   2. Cumulative swap out larger than swap
   3. Cumulative swap in larger than cumulative swap out

The following diagrams show Cumulative Swap In (red), Cumulative Swap Out (blue), Swap (green) and  Cumulative Swap Out - Cumulative Swap In (black) for different memory limits:

<img src="https://twiki.cern.ch/twiki/pub/ITSDC/FomTool/Example1.png" width="400" height="250" border="0"/>
<img src="https://twiki.cern.ch/twiki/pub/ITSDC/FomTool/Example2.png" width="400" height="250" border="0"/>
<img src="https://twiki.cern.ch/twiki/pub/ITSDC/FomTool/Example3.png" width="400" height="250" border="0"/>

In the first scenario pages are swapped out and most of them are not read back into RAM. Therefore, cumulative swap out is similar to swap. In the second case, cumulative swap out is way larger than swap. This means that certain pages were read back into RAM and the difference between cumulative swap out and swap in is similar to swap. In the third case cumulative swap in becomes larger than cumulative swap out. This can happen, because a page once swapped out and read back into RAM will be in the swap cache. As long as the page is not modified the page can be read multiple times from the swap cache (this increases the swap in), but the unmodified page won't be written to the swapfile due to performance reasons (therefore no swap out). The plots were obtained from a reconstruction job and the third plot might indicate that parts of the detector description/magnetic fieldmap went into swap. Since these datasets are used in read-only mode, the swap in value will drastically increase but not the swap out value. This scenario has to be avoided because it clearly indicates that the memory limit was way too low.

## Monitoring
The following command starts the application and tracks the page status:
```bash
Monitor.py --interval=60 --cgroup=test --directory=testrun --limit=1500M --binary="/usr/bin/python test.py"
```
Monitor.py (located in <install_prefix>/bin) takes the following arguments:
   * interval: time to wait in seconds before the next snapshot will be taken. If interval is not set, the script expects SIGUSR
   * cgroup: the name of the cgroup to which the process shall be assigned. It needs to have the permission of the user. The script will then create a subgroup FOM in this cgroup. Howto setup cgroup: ```sudo cgcreate -a USERNAME -g freezer,memory:test``` or have a look at: https://twiki.cern.ch/twiki/bin/view/ITSDC/ProfAndOptExperimentsApps#Linux_Control_Groups
   * directory: where the output files will be written
   * limit: when the process shall start swapping
   * binary: command to be executed as subprocess. It will inherit the environment from the parent shell.

The malloc hook can be configures with the following environment variables:
   * **MALLOC_INTERPOSE_SHIFT** defines minimum size of allocation which will be tracked (default: 10 = 8 kB) 
   * **MALLOC_INTERPOSE_DEPTH** defines the maximum stacktrace depth which will be analyzed (default: 100 - in CERN applications stacktraces can easily have a depth of 70 due to the Python-C++ layer)
   * **MALLOC_INTERPOSE_OUTFILE** defines the outputfile (default: mallocOutputFile%p - the  malloc hook will replace %p with the corresponding pid)



In each iteration it writes out a file, like **iteration0001** , and the files have a format like the following:
```bash
10179127.008
1       0x19cf000       27062272        10      00
1       0x19d0000       27066368        00      00
1       0x19d1000       27070464        00      00
1       0x19d2000       27074560        00      00
```

   * 1st line: time-stamp of this iteration
   * other lines: information about the pages allocated on the heap
   * 1st column: iteration number
   * 2nd column: hex address of the page
   * 3rd column integer value of the address
   * 4th column Bit63 Bit62 of the pagemap: 00=never loaded 01=in swap 10=in Ram
   * 5th column Bit61 (page is file-page or shared-anon) and Bit55  (pte is soft-dirty)  

The malloc hook records maloc, realloc, calloc calls. It writes for each process 3 files:
   * malloc calls (binary output that can be transformed into ASCII output with binRecord2txt)
   * maps file
   * symbol lookup table
The malloc output file has the following format:

```bash
13794986.410 2 0x18b7000 0x18b7fff 0x18b71a0 768 : 0 1 2 3 4 5 6 7 8 9 10 11
13794986.431 1 0x7f54df999000 0x7f54df9d9fff 0x7f54df999010 262144 : 12 13 2 3 4 5 6 7 8 9 10 11
13794986.433 1 0x18b8000 0x18b8fff 0x18b8130 280 : 12 2 14 15 16 6 7 8 9 10 11
```
   * 1st column: timestamp
   * 2nd column: id  for allocation type (malloc, realloc, calloc)
   * 3rd column: beginning of the page to which the allocation belongs
   * 4th column: end of page to which the allocation belongs
   * 5th column: pointer malloc has returned
   * 6th column: size of allocation
   * rest: stack IDs

The symbol lookup table has the following format:

```bash
0	realloc+0x78 @ ip=0x7f54df5e6798 sp=0x7fffd03fd4f0
1	PyObject_Malloc+0x2c3 @ ip=0x7f54df27c113 sp=0x7fffd03fd520
2	_PyObject_GC_Malloc+0x19 @ ip=0x7f54df327929 sp=0x7fffd03fd560
```
   * 1st column: stackID
   * 2nd column: function name + offset
   * 3rd column: instruction pointer
   * 4th column: stackpointer

When the application finishes, a summary file **FOMSummary.json** will be written. 

## Postprocessing
Some basic analysis workflows are provided and Python scripts are located under  **install/python/postprocessing**. These workflows can be easily extended or adjusted.
Following scripts are currently provided:
 
   * GeneratePlot.py
      * Reads all output files with the name **iteration** and generates graphical output (png format)
      * Defines gnuplot command, sets correct resolution, set ymin and xmax etc.
      * yaxis = different iterations
      * xaxis = pages on the heap
      * Red pixel: page in swap
      * Green pixel: page in RAM
      * Grey pixel: page not loaded
      * Example output: <img src="https://twiki.cern.ch/twiki/pub/ITSDC/FomTool/gnuplotOutput.png" width="800" height="50" border="0"/>
      * The resolution can lead to problems for standard image viewers:  We advise using **nip2** in order to load the generated png-file. See further details about **nip2** here http://www.vips.ecs.soton.ac.uk/index.php?title=VIPS
      * The graphical output allows to analyze memory utilization patterns

   * PlotHistograms.py
      * Analyzes blocks of continuous pages in RAM/Swap/not loaded
      * Plots for each iteration a histogram with the distribution of these blocks (xaxis in logscale)
      * The scirpt makes use of the **animation** module of matplotlib and requires matplotlib versions > 1.2.0
      * The output can help to find repetitive allocation patterns

   * Postprocessing.py
      * Script consists of several steps:
         * Preparing output files: 
            * Merge and sort output files
            * Map function offsets in the symbol lookup table to sourcelines. This is currently done with **eu-addr2line** that is part of the **elfutils** package (http://rpm.pbone.net/index.php3/stat/45/idpl/13087243/numer/1/nazwa/eu-addr2line). Tests have shown that this tool is faster than **addr2line** and **gdb**. Results are written to a file ( with the ending **_Sourcelines**)  
         * Actual postprocessing:
            * Find top10 biggest blocks of continuous pages in swap/RAM/not loaded
            * Get corresponding stacktraces for the 10 biggest blocks in swap. Results are written to separate outputfiles (Hotspot1-Hotspot10)
            * Find number of pages always in RAM and most of the time in swap

The generated file ending with **_Sourcelines** has the following format:

```bash
2   _PyObject_GC_Malloc+0x19 in /var/build/71/x86_64-slc6-gcc48-dbg-build/externals/Python-2.7.6/src/Python/2.7.6/Modules/gcmodule.c:1501
3   _PyObject_GC_NewVar+0x26 in /var/build/71/x86_64-slc6-gcc48-dbg-build/externals/Python-2.7.6/src/Python/2.7.6/Modules/gcmodule.c:1532
4   PyTuple_New+0x7f in /var/build/71/x86_64-slc6-gcc48-dbg-build/externals/Python-2.7.6/src/Python/2.7.6/Objects/tupleobject.c:91
```
* 1st column: stackID
* 2nd column: function name + offset
* 4th column: filename + linenumber

## Customized postprocessing 
In order to write analysis scripts in Python: extend PYTHONPATH to find FOMTools.so. First, prepare output files (if not already done by executing Postprocessing.py):

```python
 import FOMTools
 f = open('FOMSummary.json')
 dict = json.loads(f.read())
 files = dict["Output Files"]
 for i in files:
    FOMTools.mergePages(i, i)
 mallocFile = dict["Malloc Output File"]
 mallocFile = mallocFile.replace("%p", pid)
 FOMTools.address2line(mallocFile+"_symbolLookupTable", mallocFile+"_maps", mallocFile+"_sourcelines"
```
In order to read content of merged files (begin, size, end, status) into a numpy array: 
```python
 array = FOMTools.parseMergedOutputFiles("iteration0001.merged.sorted")
 tmp = array.shape[0]/4
 array.shape = (tmp,4)
 swap  = array[numpy.where(matrix[:,3] == 1)[0]]
```
Ownership is transferred to Numpy, such that the array can be freed at the Python side by calling == del array==.

In order to get objects for a given address range:
```python
 FOMTools.openMallocFile(mallocFile)
 beginRange = swap[0,0]
 endRange = swap[0,2]
 FOMTools.getAllocationTraces(beginRange, endRange, "Result.txt", mallocFile+"_sourcelines", 0)
 FOMTools.closeMallocFile()
```
## Future Plans
   * Support for multiprocessing and mutlithreaded applications: 
      * FOM Tools can run with such applications and collect the data but the monitoring script currently only analyzes the pages of the main process.
      * The malloc hook provides already the support for forked subprocesses. 
      * In case of multiple threads, the malloc hook will only record one of the simultaneous malloc calls.
   * Implementing a Graphical User Interface
      * Most of the graphics are prepared by external tools. All these can be combined in an interactive GUI 
   * Implementing tools for reverse search:
      * Right now, FOM Tools only allows to find objects for a given address range
      * The reverse way might be also interesting: get address ranges and malloc calls for a given object (e.g. how are large allocations performed)
   * Study Bit61 and Bit55 of the pagemap:
      * FOM Tools currently writes out these bits as well
      * no studies have been done so far, since it is mostly interesting for multicore jobs (which process is un-sharing pages etc.)




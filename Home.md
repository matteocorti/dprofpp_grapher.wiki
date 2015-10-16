# dprofpp_grapher

`dprofpp_grapher` reads the output file of the Perl profiler and generates a
context insentivive call graph highlighting subroutines where the majority of the
time is spent.

## News

 * 2007-11-21 new release: 1.0.1
 * 2007-09-19 new bug fix release 0.9.2

## Usage

    Usage: dprofpp_grapher [options]
    
    Generates a graphic representation of Perl profile data
    
    Options:
    
        --format,-f        set the output format (see the GraphViz manpage for a list)
        --in,-i            input file (if not specified tmon.out is read by default)
        --help,-h,-?       this help screen
        --out,-o           output file (if not specified output is sent to standard output)
        --threshold,-t     display only subroutins with a cumumlative time
                           percentage greater or equal to the specified
                           threshold
        --verbose,-v       increase verbosity
        --version,-V       prints version information

see some usage Example examples for more details.

== Releases ==

 * you can check out the current version with svn: {{{ svn co https://svn.id.ethz.ch/dprofpp_grapher/src dprofpp_grapher}}}
 * or download the 1.0.1 release tarball [download:3 dprofpp_grapher-1.0.1.tar.gz]

You can also look at the [https://trac.id.ethz.ch/projects/dprofpp_grapher/downloads downloads section] for older releases.

=== Install ===

In distribution directory run:

{{{
    perl Makefile.PL
    make
    make install
}}}

or look at the [source:src/INSTALL INSTALL] file for details

== See also ==

 * Freshmeat project page: http://freshmeat.net/projects/dprofpp_grapher
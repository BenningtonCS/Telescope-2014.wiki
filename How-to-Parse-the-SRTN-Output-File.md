Before you may start to plot your fresh data, it has to parsed out into a format that is readable by gnuplot, your plotting program. The good news is that benevolent telescope users of the past have written these programs already and all you have to do is use them, and here's how to do just that. In the home directory of the radiotelescope computer, there are two python programs: spectrum_parse.py and meta_parse.py, for parsing out the specrtra and meta data, respectively, for your output file. Usage procedure are as follows (taken from the README provided by software engineer extraordianire E.Daniszewski):


NOTE: These scripts were written using Python 2.7 -- they are NOT Python 3.x compatibile.

To run both ```meta_parse``` and ```spectrum_parse``` scripts via the command line, only an input file must be specified. An output file name may also be specified as an optional argument.

```
$ python meta_parse.py test_data.rad
$ python spectrum_parse.py test_data.rad
```

If no output file name is specified, a default file name will be given to the output file. For the meta_parse script, the output filename format is given by:

```
meta_YYYY_MM_DD.hh-mm-ss.txt
```

similarly, for the spectrum_parse, the default is

```
spec_YYYY_MM_DD.hh-mm-ss.txt
```

To specify an output filename, simply add the -o or --output argument followed by the desired filename

```
$ python meta_parse.py test_data.rad -o meta_output.txt
```

to view the help for the scripts, use the -h or --help flags

```
$ python spectrum_parse.py -h
```


The ```meta_parse``` script lists columns of data in this order: Date, obsn, az, el, center freq, Tsys, Tant, vlsr, galactic latitude, galactic longitude, source, fstart, fstop, spacing, bw, fbw, nfreq, nsam, npoint, integ, sigma, bsw. The ```spectrum_parse``` script lists each frequency in the spectrum in the first column, and then the power values associated with each frequency in each subsequent columns.

There is also a spectrum parsing program specific for parsing out rotation curve survey files. This file is called ```rot_curve_spec_parse.py```, and the usage is the same as the previous two programs. The printing of the data is a little different, however. The first column prints the frequency channels present in the spectrum like the other parser, but then prints the velocities associated with the red/blueshift of the frequencies away from the 1420.406 MHz cetner frequency in the second column. The next column is the average spectrum for glon 0, then glon 10, then glon 20, and so on until glon 90. 
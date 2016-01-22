Opacplot2 supports a number of Opacity/EoS table formats that are listed in the [`README.md`](/luli/opacplot2). 

It is possible to directly convert between two table formats with a suitable Python script. A more systematic way consist in converting the source file to the HDF5 format which is then converted to the output format:
 
     input table -> HDF5 EoS/Opacity format  ->  output table


Convience script exist to perform this function, installed by opacplot2:  `opac_table2hdf` and `opac_hdf2table` that can be used as follows,
  
    opac_table2hdf [-h] [-t {multi,ionmix,hdf5,propaceos}] [-o OUTNAME] [--Znum ZNUM] [--Xnum XNUM] input_file
    opac_hdf2table [-h] [-t {multi,ionmix,ascii,vtk}] [-o OUTFILE] input_file

1. Setup a scientific Python environment including numpy and PyTables [see instructions](//luli/opacplot2/wiki/install_python_prerequisites) 

2. Get the LULI fork of opacplot2:
  
        git clone https://github.com/luli/opacplot2.git

3. (optional) if you have the `opg_propaceos.py` script (not distributed on github), copy it to the `opacplot2/opacplot2/` folder, then make sure it is ignored by git:
    
        cp opg_propaceos.py opacplot2/opacplot2/
        git update-index --assume-unchanged opacplot2/opacplot2/opg_propaceos.py

4. Install opacplot2:
   
        cd opacplot2/
        python setup.py install
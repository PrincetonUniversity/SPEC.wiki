## Python wrapper
Below are the steps to build python wrappers for SPEC on stellar.

1. Needed modules are 
   > i. hdf5/gcc/1.10.6 
   > ii. intel-mkl/2021.1.1 
   > iii. openmpi/gcc/4.1.0 
   > iv. anaconda3/2021.5. 
   ---
   **Note**

   FFTW is supplied as part of Intel MKL and we just need to link against MKL.

   ---
   Load the modules by running
   ```
   module load hdf5/gcc/1.10.6 intel-mkl/2021.1.1 openmpi/gcc/4.1.0 anaconda3/2021.5
   ```
2. Create conda virtual environment.
   ```
   conda create -n spec_ve python=3.8
   ```
   You have to press enter twice. Here a conda virtual environment named `spec_ve` is created with python version 3.8 and lot of packages are installed. Activate by running
   ```
   conda activate spec_ve
   ```
3. Install `cmake`, `ninja`, `scikit-build`, `numpy` using either conda or pip. 
   ```
   conda install cmake ninja scikit-build numpy
   ``` 
   or
   ```
   pip install cmake ninja scikit-build numpy
   ```
4. Install `f90wrap` by running 
   ```
   pip install git+https://github.com/zhucaoxiang/f90wrap.git
   ```
5. Clone the spec repo from github
   ```
   git clone https://github.com/PrincetonUniversity/SPEC.git
   ```
   Change the working directory by running `cd SPEC`.
6. Edit the cmake_config.json to populate correct cmake_flags. For stellar, cmake_config.json should look like 
   ```
   {
     "cmake_args": [
       "-DCMAKE_C_COMPILER=mpicc",
       "-DCMAKE_CXX_COMPILER=mpicxx",
       "-DCMAKE_Fortran_COMPILER=mpifort",
       "-DBLA_VENDOR=Intel10_64lp",
       "-DHDF5_ROOT=/usr/local/hdf5/gcc/1.10.6",
       "-DHDF5_PREFER_PARALLEL=False"]
   }
   ``` 
7. Then build the python wheel for SPEC wrapper using
   ```
   python setup.py bdist_wheel
   ```
   The resulting wheel is located in `dist` folder. Install SPEC python wrapper by running 
   ```
   pip install dist/spec*.whl
   ```

8. Install mpi4py using pip/conda. If using pip, don't forget to use `--no-cache-dir` flag
   ```
   pip install --no-cache-dir mpi4py
   ```
   or
   ```
   conda install mpi4py
   ```

## SPEC executable.
The python wrapper builds spec executable but it gets installed at an obscure location. If you mainly want SPEC executable `xspec`, the steps are similar.
1. Load the required modules. Refer to the first step in the python wrapper instructions.
2. Clone the SPEC repo and make SPEC as working directory. Refer to the 5th step above.
3. Run the cmake configuration by running
   ```
   cmake -Bbuild -S . -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpicxx -DCMAKE_Fortran_COMPILER=mpifort -DBLA_VENDOR=Intel10_64lp \
   -DHDF5_ROOT=/usr/local/hdf5/gcc/1.10.6 -DHDF5_PREFER_PARALLEL=False -DCMAKE_INSTALL_PREFIX=<SPEC_install_location>
   ```
   Please note SPEC gets installed at `<SPEC_install_location>/bin`, where `<SPEC_install_location>` is the folder of your choice. Building of SPEC library will be done in the folder `build`, where all the intermediary compilation files will be located.
4. Compile the code by running
   ```
   cmake --build build
   ```
   This command will invoke `make` build generator. Alternatively, you can switch to build folder and run make utility manually.
   ```
   cd build
   make
   ```
5. Install the SPEC executable by running
   ```
   cmake --install build
   ```
   SPEC library gets installed `<SPEC_install_location>/lib` and SPEC executable get installed at `<SPEC_install_location>/bin`
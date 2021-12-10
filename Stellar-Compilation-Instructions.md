## Python wrapper steps


1. Needed modules are 1) hdf5/gcc/1.10.6 2) intel-mkl/2021.1.1, 3) openmpi/gcc/4.1.0 4) anaconda3/2021.5. 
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

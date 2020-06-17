# Installing Vlasiator on Vorna
Vlasiator requires the following module environment:
* module load GCCcore/8.3.0
* module load OpenMPI
* module load Eigen
* export VLASIATOR_ARCH="vorna_gcc"

# Running Vlasiator jobs on Vorna



# Background on building libraries on Vorna
Zoltan and Boost need to be built for GCC. For other required libraries, follow the standard Vlasiator install instructions. This buildinghas already been done and users should be able to directly use the libraries found in /proj/groups/spacephysics. These instructions are in case they need to be rebuilt for some reason.

First download and unpack the source code
`
wget http://www.cs.sandia.gov/~kddevin/Zoltan_Distributions/zoltan_distrib_v3.83.tar.gz
wget http://freefr.dl.sourceforge.net/project/boost/boost/1.69.0/boost_1_69_0.tar.bz2
tar xvf zoltan_distrib_v3.83.tar.gz 2> /dev/null
tar xvf boost_1_69_0.tar.bz2
`
## Zoltan
Make and install
`
mkdir zoltan-build
cd zoltan-build
../Zoltan_v3.83/configure --prefix=/proj/group/spacephysics/libraries/gcc/8.3.0/zoltan/ --enable-mpi --with-mpi-compilers --with-gnumake --with-id-type=ullong
make -j 8
make install
`
Clean up
`
cd ..
rm -rf zoltan-build Zoltan_v3.83
`

## Boost
Make and install
`
cd boost_1_69_0
./bootstrap.sh
echo "using gcc : 8.3.0 : mpicxx ;" >> ./tools/build/src/user-config.jam
echo "using mpi : mpicxx ;" >> ./tools/build/src/user-config.jam
./b2 -j 8
./b2 --prefix=/proj/group/spacephysics/libraries/gcc/8.3.0/boost/ install
`
Clean up
`
cd ..
rm -rf boost_1_69_0
`
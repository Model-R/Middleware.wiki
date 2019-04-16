Os `export`s e módulos necessários para o pacote são os seguintes:

```
module load R/3.5.2_openmpi_2.0_gnu
module load openmpi/gnu/2.0.4.2

export OMPI_MCA_mpi_warn_on_fork=0

export R_LIBS_USER='/scratch/modler/marinez.siqueira/R_gnu'

export JAVA_HOME="/scratch/app/java/jdk1.8.0_201/jre"
export JAVA="/scratch/app/java/jdk1.8.0_201/jre/bin/java"
export JAVAC="/scratch/app/java/jdk1.8.0_201/bin/javac"
export JAVAH="/scratch/app/java/jdk1.8.0_201/bin/javah"
export JAR="/scratch/app/java/jdk1.8.0_201/bin/jar"
export JAVA_INCLUDE_DIR=/scratch/app/java/jdk1.8.0_201/include
export JAVA_LD_LIBRARY_PATH=/scratch/app/java/jdk1.8.0_201/lib
export JAVA_CPPFLAGS="-I/scratch/app/java/jdk1.8.0_201/include -I/scratch/app/java/jdk1.8.0_201/include/linux"
export JAVA_LIBS="-L/scratch/app/java/jdk1.8.0_201/jre/lib/amd64/server -ljvm -L/scratch/app/xz-utils/5.2.2_intel/lib"

export PATH=/scratch/app/java/jdk1.8.0_201/bin:$PATH
export LD_LIBRARY_PATH=/scratch/app/java/jdk1.8.0_201/jre/lib/amd64:/scratch/app/java/jdk1.8.0_201/jre/lib/amd64/server:$LD_LIBRARY_PATH

module load gdal/2.4
module load proj/6.0

export LD_LIBRARY_PATH="/scratch/modler/marinez.siqueira/geos/lib:$LD_LIBRARY_PATH"
export PATH="/scratch/modler/marinez.siqueira/geos/bin:$PATH"
```
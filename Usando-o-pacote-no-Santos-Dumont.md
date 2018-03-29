Os `export`s e módulos necessários para o pacote são os seguintes:

```
module load R/3.4.3_gnu
module load openmpi/1.10_gnu

export OMPI_MCA_mpi_warn_on_fork=0

export R_LIBS_USER='/scratch/ebiodiv/marinez.siqueira/R_gnu'

export JAVA_HOME="/scratch/app/java/jdk1.8.0_102/jre"
export JAVA="/scratch/app/java/jdk1.8.0_102/jre/bin/java"
export JAVAC="/scratch/app/java/jdk1.8.0_102/bin/javac"
export JAVAH="/scratch/app/java/jdk1.8.0_102/bin/javah"
export JAR="/scratch/app/java/jdk1.8.0_102/bin/jar"
export JAVA_INCLUDE_DIR=/scratch/app/java/jdk1.8.0_102/include
export JAVA_LD_LIBRARY_PATH=/scratch/app/java/jdk1.8.0_102/lib
export JAVA_CPPFLAGS="-I/scratch/app/java/jdk1.8.0_102/include -I/scratch/app/java/jdk1.8.0_102/include/linux"
export JAVA_LIBS="-L/scratch/app/java/jdk1.8.0_102/jre/lib/amd64/server -ljvm -L/scratch/app/xz-utils/5.2.2_intel/lib"

export PATH=/scratch/app/java/jdk1.8.0_102/bin:$PATH
export LD_LIBRARY_PATH=/scratch/app/java/jdk1.8.0_102/jre/lib/amd64:/scratch/app/java/jdk1.8.0_102/jre/lib/amd64/server:$LD_LIBRARY_PATH

module load gdal/2.1.2
module load proj-4/9.3

export LD_LIBRARY_PATH="/scratch/ebiodiv/marinez.siqueirageos/lib:$LD_LIBRARY_PATH"
export PATH="/scratch/ebiodiv/marinez.siqueira/geos/bin:$PATH"
```
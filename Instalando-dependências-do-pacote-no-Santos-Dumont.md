Esse documento detalha como instalar as dependências do pacote [Model-R](https://github.com/Model-R/modelr_pkg) no [Santos Dumont](http://sdumont.lncc.br/).

Primeiramente, crie um diretório para manter os pacotes R na sua área no scratch:

```
mkdir /scratch/ebiodiv/marinez.siqueira/R_gnu
```
e carregue o módulo do R
```shell
module load R/3.4.3_gnu
```

# Instalação dos pacotes sem dependências externas

OBS: nessa etapa e nas seguintes, o diretório passado via parâmetro `lib` é o criado na etapa acima. Troque `/scratch/ebiodiv/marinez.siqueira/R_gnu` para o diretório correspondente se necessário.

```shell
R -e "install.packages('raster', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu')"
R -e "install.packages('dismo', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu')"
R -e "install.packages('e1071', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu')"
R -e "install.packages('kernlab', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu')"
R -e "install.packages('maps', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu')"
R -e "install.packages('randomForest', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu')"
R -e "install.packages('data.table', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu')"
```

# Instalação do rJava

Carregue o módulo do Java:

```shell
module load java/jdk-8u102
```

Exporte as seguintes variáveis de ambiente para o R conseguir compilar o rJava:

```shell
export JAVA_HOME="/scratch/app/java/jdk1.8.0_102/jre"
export JAVA="/scratch/app/java/jdk1.8.0_102/jre/bin/java"
export JAVAC="/scratch/app/java/jdk1.8.0_102/bin/javac"
export JAVAH="/scratch/app/java/jdk1.8.0_102/bin/javah"
export JAR="/scratch/app/java/jdk1.8.0_102/bin/jar"
export JAVA_INCLUDE_DIR=/scratch/app/java/jdk1.8.0_102/include
export JAVA_LD_LIBRARY_PATH=/scratch/app/java/jdk1.8.0_102/lib
export JAVA_CPPFLAGS="-I/scratch/app/java/jdk1.8.0_102/include -I/scratch/app/java/jdk1.8.0_102/include/linux"
export JAVA_LIBS="-L/scratch/app/java/jdk1.8.0_102/jre/lib/amd64/server -ljvm -L/scratch/app/xz-utils/5.2.2_intel/lib"
```

OBS: o módulo `java/jdk-8u102` não está configurando `PATH` e `LD_LIBRARY_PATH` ao ser carregado. Então as linhas abaixo são necessárias:

```shell
export PATH=/scratch/app/java/jdk1.8.0_102/bin:$PATH
export LD_LIBRARY_PATH=/scratch/app/java/jdk1.8.0_102/jre/lib/amd64:/scratch/app/java/jdk1.8.0_102/jre/lib/amd64/server:$LD_LIBRARY_PATH
```

Instale o rJava:

```shell
R -e "install.packages('rJava', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu')"
```

# Instalação do rgeos

Baixe os fontes do geos e os descompacte:

```shell
wget -c http://download.osgeo.org/geos/geos-3.6.2.tar.bz2
tar xjvf geos-3.6.2.tar.bz2
```

Compile-os:

```shell
cd geos-3.6.2
./configure --prefix=$SCRATCH/geos
make
```

Teste-os

```shell
module load gcc-6/6.2

make check
```

Instale-os:

```shell
make install
```

Exporte as variáveis de ambiente para o R conseguir compilar o rgeos:

```shell
export LD_LIBRARY_PATH="/scratch/ebiodiv/marinez.siqueira/geos/lib:$LD_LIBRARY_PATH"
export PATH="/scratch/ebiodiv/marinez.siqueira/geos/bin:$PATH"
```

Instale o rgeos:

```shell
R -e "install.packages('rgeos', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu')"
```

# Instalação do rgdal

Carregue os módulos `gdal/2.1.2` e `proj-4/9.3`:

```shell
module load gdal/2.1.2
module load proj-4/9.3
```

Instale o `rgdal`:

```shell
R -e "install.packages('rgdal', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu', configure.args = c('--with-proj-include=/scratch/app/proj-4/9.3/include', '--with-proj-lib=/scratch/app/proj-4/9.3/lib'))"
```

# Instalação do Rmpi

Carregue o módulo do OpenMPI:

```shell
module load openmpi/1.10_gnu
```

Instale o Rmpi:

```
R -e "install.packages('Rmpi', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/marinez.siqueira/R_gnu')"
```
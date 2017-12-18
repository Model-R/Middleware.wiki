Como instalar as dependências do pacote [Model-R](https://github.com/Model-R/modelr_pkg) no [Santos Dumont](http://sdumont.lncc.br/):

1) carregue o módulo que fornece o R

```
module load R/3.3.1_intel
```

2) carregue o módulo MKL

```
source /scratch/app/modulos/intel-psxe-2016.2.062.sh
```

3) instale os pacotes

3.1) crie um diretório local para manter os pacotes R que serão instalados

```
mkdir /scratch/ebiodiv/guilherme.gall/R
```

3.2) instale os pacotes

```
R -e "install.packages('raster', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/guilherme.gall/R')"
R -e "install.packages('XML', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/guilherme.gall/R')"
R -e "install.packages('snowfall', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/guilherme.gall/R')"
R -e "install.packages('dismo', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/guilherme.gall/R')"
```

OBS: para instalar o RGDAL, 1º é necessário carregar os módulos `gdal` e `proj`

```
module load gdal/2.1.2
module load proj-4/9.3
```
```
module load gcc-6/6.2
```

e depois

```
R -e "install.packages('rgdal', repos='http://cran.rstudio.com/', lib='/scratch/ebiodiv/guilherme.gall/R', configure.args = c("--with-proj-include=/scratch/app/proj-4/9.3/include", "--with-proj-lib=/scratch/app/proj-4/9.3/lib"))"
```

Compilando geos e instalando pacote R `rgeos`:

```
export LD_LIBRARY_PATH=/scratch/ebiodiv/guilherme.gall/geos/lib:$LD_LIBRARY_PATH
export PATH=/scratch/ebiodiv/guilherme.gall/geos/bin:$PATH
R -e "install.packages('rgeos', repo='http://cran.rstudio.com/', lib='/scratch/ebiodiv/guilherme.gall/R')"
```

Carregando módulos e exportando variáveis para usar o rJava:

```
module load java/jdk-8u102
```

```
export JAVA_HOME="/scratch/app/java/jdk1.8.0_102/jre"
export JAVA="/scratch/app/java/jdk1.8.0_102/jre/bin/java"
export JAVAC="/scratch/app/java/jdk1.8.0_102/bin/javac"
export JAVAH="/scratch/app/java/jdk1.8.0_102/bin/javah"
export JAR="/scratch/app/java/jdk1.8.0_102/bin/jar"
```
```
export JAVA_INCLUDE_DIR=/scratch/app/java/jdk1.8.0_102/include
export JAVA_LD_LIBRARY_PATH=/scratch/app/java/jdk1.8.0_102/lib
export JAVA_CPPFLAGS="-I/scratch/app/java/jdk1.8.0_102/include -I/scratch/app/java/jdk1.8.0_102/include/linux"
export JAVA_LIBS="-L/scratch/app/java/jdk1.8.0_102/jre/lib/amd64/server -ljvm -L/scratch/app/xz-utils/5.2.2_intel/lib"
```
```
export CPPFLAGS="$CPPFLAGS -fPIC"
```
## Team

* FAWA

## Getting Started

These instructions will give you an overview of the project and instructions to run on your local machine for development and testing purposes.

## Files
__Code:__ final.py

__Dataset:__ CSV local file path or url addres

## Classes
### 1. FindNan

Attributes: ```df ```

Methods:

### 2. AvaliaTax

Attributes: ```vaziop, deafaultFile```

Methods:

```
__init__(self)

pandasAdapter(pandasDataFrame)

verificaTaxonomiaAsNumpy(dadosd)
```
  
### 3. wana

Attributes: ```dados, df, dict_header, header, auxh```

Methods:

```
__init__(self,file,sep)

dict()

entry()

show_and_save()
```

### 4. mapear

Attributes: ```dados, chave```

Methods:

```
__init__(caminho,sep,chave)

Validar_localidade(coordenadas, UF)
```
## Download:

[package](https://github.com/felipexp8/Avaliando_qualidade_dados_de_ocorrencia/tree/master/Entregas/Grupo_Felipe_Wana_Andre_Alexandre/package)

## Installing
 * Create a conda environment 

``` conda create -n environment name ```

* Install package

``` pip(or pip3) install . --user```

## Exemplo

```
#importing
from FAWA.final import *

#class Findan
dados = FindNan(filepath)
#print result of class FinNan
print(FindNan(dados))

#Cass AvaliaTax
#adapting data
panas_to_numpy = AvaliaTax.pandasAdapter(dados.df)
#print result of AvaliaTax
print(AvaliaTax.verificaTaxonomiaAsNumpy(pandas_to_numpy))

#Class wana (filtering)
filter_w  = wana()
filter_w.file0  = dados.df
#creating a dictionary
filter_w.dict()
#get entry from user and save result
filter_w.show_and_save()
   
#Class mapear
map = mapear()
map.validar_localidade(dados.df.Longitude.loc[2], dados.df.Latitude.loc[2],"RR") 

```

## Authors:

* Felipe
* Wana
* Andre
* Alexandre



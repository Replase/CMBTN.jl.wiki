## En esta parte del wiki se describirán los archivos encontrados en [Replase/CMBTN/src](https://github.com/Replase/CMBTN.jl/tree/master/src)

1. El primer archivo es: [CMBTN.jl](https://github.com/Replase/CMBTN.jl/blob/master/src/CMBTN.jl)
Incluye pocas líneas de código ya que <...>
```julia
module CMBTN

include("help.jl")
end # module
```
Va a devolver la información ya dividida por Estados, Población, etc. todos los datos que se pidieron

2. El segundo archivo es: [Natalidad](https://github.com/Replase/CMBTN.jl/blob/master/src/Natalidad.jl)
En este archivo encontraremos las funciones responsables de <...> 
Se llama la función, y se ingresa el año que se desea (1994-2019) 
Se convierte a JSON, se pasa a un string, se parsea, regresa un diccionario
Se regresa obj, 
índice es el verificador

La primera dirección es el total

3. El tercer archivo es muy parecido al segundo 


3. El tercer archivo es: [help](https://github.com/Replase/CMBTN.jl/blob/master/src/help.jl)
Por último, aquí se encuentra <...>
decompress
Descomprime el archivo, está sobrecargada, devuelve el archivo, le mandas la dirección a donde quieres que se vaya. La función lo descomprime y lo guarda en donde estás trabajando (en docs lo guarda en docs). 

DFCSV
Para pasar de un CSV a un DataFrames, si es true es CSV con punto y coma,  si es false entonces es CSV con comas

filecsv 
envía un Dataframe y guarda en un CSV en donde estás trabajando

downl
Envías un string de un URL de un archivo y su dirección donde quieres que se guarde, va a devolver el string donde está guardado
Si no le mandas dirección se guarda donde estás trabajando

a=HTTP 
Descarga un archivo y lo guarda en la dirección que lo mandaste

downA 
Envías API y devuelve un diccionario, pasa la API a un string 





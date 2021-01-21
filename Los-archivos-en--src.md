## En esta parte del wiki se describirán los archivos encontrados en [Replase/CMBTN/src](https://github.com/Replase/CMBTN.jl/tree/master/src)

### 1. El primer archivo es: [CMBTN.jl](https://github.com/Replase/CMBTN.jl/blob/master/src/CMBTN.jl)
Incluye las líneas de código fundamentales para que el Pkg funcione:

```julia
include("help.jl")
include("data.jl")
include("info.jl")
include("extracDatosNatyMor.jl")
```

También va a devolver la información ya dividida según el valor que se desee obtener:

``` julia
    value=deleteat!(value,1)
    pob=value[1:32]
    edad=value[33:64]
    fecun=value[65:96]
    naci=value[97:128]
    defun=value[129:160]
    dens=value[161:192]
    homb=value[225:256]
    muje=value[257:288]
    indi=value[193:224]
```


### 2. El segundo archivo es: [apis](https://github.com/Replase/CMBTN.jl/blob/master/src/apis.jl)
En este archivo encontraremos las APIs a través de las cuales se extrae la información directamente del INEGI.

``` julia
Nacimientos = 
[HTTP.get("https://www.inegi.org.mx/app/api/indicadores/desarrolladores/jsonxml/INDICATOR/1002000026,1002000027,1002000028/es/0700/false/BISE/2.0/5568de47-3c5d-eb22-1c3c-9d4294ee5b77?type=json"), 
<...>
HTTP.get("https://www.inegi.org.mx/app/api/indicadores/desarrolladores/jsonxml/INDICATOR/1002000026,1002000027,1002000028/es/07000032/false/BISE/2.0/5568de47-3c5d-eb22-1c3c-9d4294ee5b77?type=json")]

Muertes = 
[HTTP.get("https://www.inegi.org.mx/app/api/indicadores/desarrolladores/jsonxml/INDICATOR/1002000030,1002000031,1002000032/es/0700/false/BISE/2.0/5568de47-3c5d-eb22-1c3c-9d4294ee5b77?type=json"),
<...>
HTTP.get("https://www.inegi.org.mx/app/api/indicadores/desarrolladores/jsonxml/INDICATOR/1002000030,1002000031,1002000032/es/07000032/false/BISE/2.0/5568de47-3c5d-eb22-1c3c-9d4294ee5b77?type=json"),]
```

### 3. El tercer archivo es: [data](https://github.com/Replase/CMBTN.jl/blob/master/src/data.jl)
Esta función sirve para convertir un vector a un diccionario con el cual después se puede trabajar en el código.
``` julia
function inegi(dic::Dict)::Vector
      a=get(dic,"Series",3)
      vector=Vector{Dict{String,Any}}(undef,1)
      for x in a
            obs=get(x,"OBSERVATIONS",3)
            data=get(obs[1],"OBS_VALUE",3)
            ind=get(x,"INDICADOR",3)
            dic2=Dict("INDICADOR"=>ind,"OBS_VALUE"=>data)
            push!(vector,dic2)
      end
```
Esta función parsea un URL y regresa `f` la cual es un identificador para el estado con el cual se quiera trabajar.
``` julia
function estadoid(url::String)::Int64
      a=url[182:189]
      f=parse(Int64,a)
      f=f-7000000
      return f
end
```
Esta función verifica si se desea trabajar con un indicador o con un valor.
``` julia
function dataind(vect::Vector,g::Bool)::Vector
      vec=Vector(undef,1)
      if g                                                                              ### true indicadores
            for x in vect
                  push!(vec,get(x,"INDICADOR",0))
            end
      else                                                                                ##false valores
            for x in vect
                  push!(vec,get(x,"OBS_VALUE",0))
            end
      end
      deleteat!(vec,1)
      return vec
end
```

La primera dirección es el total


### 4. El cuarto archivo es: [extracDatosNatyMor](https://github.com/Replase/CMBTN.jl/blob/master/src/extracDatosNatyMor.jl)
Esta función se encarga de acceder a la información de natalidad o mortalidad según se pida, para después ingresar el año con el que se desea trabajar (en un rango de 1994-2019).
Luego se convierte a JSON, se pasa a un string, el cual se parsea y regresa un diccionario.

Se llama la función, y se ingresa el año que se desea (1994-2019).
Se convierte a JSON, se pasa a un string, se parsea, regresa un diccionario.
`indice` es el verificador para determinar si se encuentra o no el año solicitado.


``` julia
function Cantidad_total_de(categoria::String,anio::String)::Int
    if lowercase(categoria) == "natalidad"
        a = Nacimientos[1]
    elseif lowercase(categoria) == "mortalidad"
        a = Muertes[1]
    end
    b = convertir_a_json(a)
    indice = 0
    if convert_string_to_int(anio) >=1994 && convert_string_to_int(anio) <=2019
        for i in 1:length(b.vals[14][1]["OBSERVATIONS"])
            if anio == b.vals[14][1]["OBSERVATIONS"][i]["TIME_PERIOD"]
                indice = i
            end
        end
        if indice != 0
            dato = b.vals[14][1]["OBSERVATIONS"][indice]["OBS_VALUE"]
            dato = convert_string_to_int(dato)
            return dato
        end
        println("Año no encontrado")
        return 0
    end
        println("No se tiene registro de natalidad en éste año")
        return 0
end
```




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





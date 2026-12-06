# Importaciones y configuración

Aquí importamos las librerías y establecemos la ruta de los datos.


```python
import pandas as pd
import requests
import json
import time
import os
import boto3

from pathlib import Path
from dotenv import load_dotenv
from datetime import datetime, timezone

DATA_DIR = Path("../data")
```

# Carga de los csv

Leemos ambos CSV teniendo en cuenta sus diferentes formatos.


```python
# 1. Descargar los csv 
df_miteco = pd.read_csv(DATA_DIR / "playas.csv", sep=",", encoding="utf-8", dtype={"Código_IN": str})
df_aemet = pd.read_csv(DATA_DIR / "playas_codigos.csv", sep=";", encoding="ISO-8859-1", dtype={"ID_MUNICIPIO": str, "ID_PLAYA": str})

# 2. Normalizar los identificadores
df_miteco["Código_IN"] = df_miteco["Código_IN"].str.zfill(5)
df_aemet["ID_MUNICIPIO"] = df_aemet["ID_MUNICIPIO"].str.zfill(5)
df_aemet["ID_PLAYA"] = df_aemet["ID_PLAYA"].str.zfill(7)

print("Catálogos cargados correctamente")
```

    Catálogos cargados correctamente
    

# Exploración de los catálogos

Aquí mostramos las dimensiones y una pequeña muestra de cada fichero.


```python
# 3. Información
# Información del catálogo MITECO
print("CATÁLOGO MITECO")
print("Dimensiones:", df_miteco.shape)
display(df_miteco.head(3))

# Información del catálogo AEMET
print("\nCATÁLOGO AEMET")
print("Dimensiones:", df_aemet.shape)
display(df_aemet.head(3))
```

    CATÁLOGO MITECO
    Dimensiones: (3554, 80)
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>X</th>
      <th>Y</th>
      <th>OBJECTID</th>
      <th>Comunidad_</th>
      <th>Provincia</th>
      <th>Isla</th>
      <th>Código_IN</th>
      <th>Término_M</th>
      <th>Web_munici</th>
      <th>Identifica</th>
      <th>...</th>
      <th>Dirección</th>
      <th>Teléfono_</th>
      <th>Distancia1</th>
      <th>Composici</th>
      <th>Fachada_Li</th>
      <th>Espacio_pr</th>
      <th>Espacio__1</th>
      <th>Coordena_4</th>
      <th>Coordena_5</th>
      <th>URL_MAGRAM</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>-543984.9557</td>
      <td>4.370555e+06</td>
      <td>1</td>
      <td>Andalucía</td>
      <td>Málaga</td>
      <td></td>
      <td>29069</td>
      <td>Marbella</td>
      <td>http://www.marbella.es</td>
      <td>316.0</td>
      <td>...</td>
      <td>A-7 Km. 186,7 (Marbella)</td>
      <td>951976669</td>
      <td>6 km.</td>
      <td>Arena</td>
      <td>Urbana</td>
      <td>No</td>
      <td></td>
      <td>-4.8867</td>
      <td>36.5066</td>
      <td>https://sig.miteco.gob.es/93/ClienteWS/Guia-Pl...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>-529891.9081</td>
      <td>4.367771e+06</td>
      <td>2</td>
      <td>Andalucía</td>
      <td>Málaga</td>
      <td></td>
      <td>29069</td>
      <td>Marbella</td>
      <td>http://www.marbella.es</td>
      <td>318.0</td>
      <td>...</td>
      <td>A-7 Km. 186,7 (Marbella)</td>
      <td>951976669</td>
      <td>7 km.</td>
      <td>Arena / Grava</td>
      <td>Urbana</td>
      <td>No</td>
      <td></td>
      <td>-4.7601</td>
      <td>36.4865</td>
      <td>https://sig.miteco.gob.es/93/ClienteWS/Guia-Pl...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>-524448.3850</td>
      <td>4.367937e+06</td>
      <td>3</td>
      <td>Andalucía</td>
      <td>Málaga</td>
      <td></td>
      <td>29070</td>
      <td>Mijas</td>
      <td>http://www.mijas.es</td>
      <td>330.0</td>
      <td>...</td>
      <td>A-7 Km. 186,7 (Marbella)</td>
      <td>951976669</td>
      <td>10 km.</td>
      <td>Arena / Roca / Grava</td>
      <td>Urbana</td>
      <td>Sí</td>
      <td>Zona de Especial Conservación Calahonda (ES617...</td>
      <td>-4.7112</td>
      <td>36.4877</td>
      <td>https://sig.miteco.gob.es/93/ClienteWS/Guia-Pl...</td>
    </tr>
  </tbody>
</table>
<p>3 rows × 80 columns</p>
</div>


    
    CATÁLOGO AEMET
    Dimensiones: (591, 8)
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID_PLAYA</th>
      <th>NOMBRE_PLAYA</th>
      <th>ID_PROVINCIA</th>
      <th>NOMBRE_PROVINCIA</th>
      <th>ID_MUNICIPIO</th>
      <th>NOMBRE_MUNICIPIO</th>
      <th>LATITUD</th>
      <th>LONGITUD</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0301101</td>
      <td>Raco de l'Albir</td>
      <td>3</td>
      <td>Alacant/Alicante</td>
      <td>03011</td>
      <td>l'Alfàs del Pi</td>
      <td>38º 34' 31"</td>
      <td>-00º 03' 52"</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0301401</td>
      <td>Sant Joan / San Juan</td>
      <td>3</td>
      <td>Alacant/Alicante</td>
      <td>03014</td>
      <td>Alicante/Alacant</td>
      <td>38º 22' 48"</td>
      <td>-00º 24' 32"</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0301408</td>
      <td>El Postiguet</td>
      <td>3</td>
      <td>Alacant/Alicante</td>
      <td>03014</td>
      <td>Alicante/Alacant</td>
      <td>38º 20' 46"</td>
      <td>-00º 28' 38"</td>
    </tr>
  </tbody>
</table>
</div>


# Selección de municipios de Asturias

Filtramos las playas de MITECO y obtenemos sus códigos INE únicos.


```python
# 4. Seleccionamos Asturias para ver los datos
df_asturias = df_miteco[df_miteco["Provincia"] == "Asturias"]

# 5. Obtener códigos INE
municipios_ine = df_asturias["Código_IN"].drop_duplicates()

print("SELECCIÓN DE ASTURIAS")
print("Playas en MITECO:", len(df_asturias))
print("Municipios encontrados:", len(municipios_ine))
```

    SELECCIÓN DE ASTURIAS
    Playas en MITECO: 208
    Municipios encontrados: 19
    

# Selección de las 15 playas de AEMET

Buscamos los municipios anteriores en el catálogo AEMET y seleccionamos un máximo de 15 playas.


```python
# 6. Buscar los municipios
df_aemet_ast = df_aemet[df_aemet["ID_MUNICIPIO"].isin(municipios_ine)]

# 7. 15 playas
df_playas_selec = df_aemet_ast.head(15)

# 8. Extraer identificadores de las playas
ids_playas = df_playas_selec["ID_PLAYA"].tolist()

# Mostrar resultados
print("SELECCIÓN DE PLAYAS AEMET")
print("Playas disponibles:", len(df_aemet_ast))
print("Playas seleccionadas:", len(ids_playas))

display(df_playas_selec[["ID_PLAYA", "NOMBRE_PLAYA", "NOMBRE_MUNICIPIO"]])
```

    SELECCIÓN DE PLAYAS AEMET
    Playas disponibles: 26
    Playas seleccionadas: 15
    


<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>ID_PLAYA</th>
      <th>NOMBRE_PLAYA</th>
      <th>NOMBRE_MUNICIPIO</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>363</th>
      <td>3301303</td>
      <td>Arenal de Moris</td>
      <td>Caravia</td>
    </tr>
    <tr>
      <th>364</th>
      <td>3301403</td>
      <td>Candás - La Palmera</td>
      <td>Carreño</td>
    </tr>
    <tr>
      <th>365</th>
      <td>3301406</td>
      <td>Xivares</td>
      <td>Carreño</td>
    </tr>
    <tr>
      <th>366</th>
      <td>3301608</td>
      <td>Salinas - San Juan, El Espartal</td>
      <td>Castrillón</td>
    </tr>
    <tr>
      <th>367</th>
      <td>3301704</td>
      <td>Peñarronda</td>
      <td>Castropol</td>
    </tr>
    <tr>
      <th>368</th>
      <td>3301804</td>
      <td>Arnielles</td>
      <td>Coaña</td>
    </tr>
    <tr>
      <th>369</th>
      <td>3301903</td>
      <td>La Isla</td>
      <td>Colunga</td>
    </tr>
    <tr>
      <th>370</th>
      <td>3302117</td>
      <td>San Pedro de Bocamar</td>
      <td>Cudillero</td>
    </tr>
    <tr>
      <th>371</th>
      <td>3302120</td>
      <td>La Concha de Artedo</td>
      <td>Cudillero</td>
    </tr>
    <tr>
      <th>372</th>
      <td>3302302</td>
      <td>Pormenande</td>
      <td>El Franco</td>
    </tr>
    <tr>
      <th>373</th>
      <td>3302403</td>
      <td>San Lorenzo</td>
      <td>Gijón</td>
    </tr>
    <tr>
      <th>374</th>
      <td>3302509</td>
      <td>Santa Marina de Luanco</td>
      <td>Gozón</td>
    </tr>
    <tr>
      <th>375</th>
      <td>3303402</td>
      <td>Otur</td>
      <td>Valdés</td>
    </tr>
    <tr>
      <th>376</th>
      <td>3303407</td>
      <td>Primera y Segunda de Luarca</td>
      <td>Valdés</td>
    </tr>
    <tr>
      <th>377</th>
      <td>3303612</td>
      <td>Niembro, Toranda</td>
      <td>Llanes</td>
    </tr>
  </tbody>
</table>
</div>


# Cargar las variables de entorno


```python
load_dotenv("../src/.env")

api_key = os.getenv("AEMET_API_KEY")

if not api_key:
    raise ValueError("Falta AEMET_API_KEY en el archivo .env")

print("API Key cargada correctamente.")
```

    API Key cargada correctamente.
    

# Consultar una playa de prueba
Leer la URL temporal que devuelve AEMET en el campo datos y consultar esa URL para obtener la predicción.


```python
# 9. Seleccionamos identificador de la primera playa
id_playa = ids_playas[0]

# 10. Construimos la URL del endpoint de AEMET utilizando el ID de la playa
url_endpoint = f"https://opendata.aemet.es/opendata/api/prediccion/especifica/playa/{id_playa}"

# 11. Preparamos las cabeceras de la petición incluyendo la API Key y el formato de respuesta esperado (JSON)
headers = {"api_key": api_key, "Accept": "application/json"}

try:
    # 12. PRIMERA PETICIÓN: consultamos endpoint --> obtener la URL temporal
    resp_control = requests.get(url_endpoint, headers=headers, timeout=10)

    # Comprobamos que la respuesta HTTP no contiene errores (404, 500, etc.)
    resp_control.raise_for_status()

    # Convertimos la respuesta recibida a un diccionario de Python
    info_control = resp_control.json()

    # 13. Comprobamos si ha encontrado los datos (200)
    if info_control.get("estado") == 200:

        # Recuperamos la URL temporal donde se encuentra la predicción meteorológica
        url_datos_finales = info_control["datos"]

        # 14. SEGUNDA PETICIÓN: accedemos a la URL temporal para descargar la predicción
        resp_datos = requests.get(url_datos_finales, timeout=10)

        # Comprobamos que la descarga de los datos no ha producido errores HTTP
        resp_datos.raise_for_status()

        # Indicamos la codificación de los datos para interpretar los caracteres especiales
        resp_datos.encoding = "ISO-8859-15"

        # Convertimos el contenido JSON descargado a una estructura de Python
        datos_prediccion = resp_datos.json()

        # Mostramos un mensaje indicando que la descarga y el guardado han terminado
        print("Predicción descargada correctamente.")
        print("Playa:", id_playa)

    else:
        # Si AEMET no devuelve el estado 200, informamos de que no hay predicción disponible
        print("AEMET no dispone de predicción para esta playa.")

# 15. Gestionamos los errores HTTP, como códigos 404, 429 o 500
except requests.exceptions.HTTPError as e:
    print("Error HTTP:", e)

# Gestionamos los casos en los que AEMET tarda demasiado en responder
except requests.exceptions.Timeout:
    print("La petición a AEMET ha superado el tiempo de espera.")

# Gestionamos otros errores relacionados con la conexión o las peticiones
except requests.exceptions.RequestException as e:
    print("Error de conexión:", e)

# 16. Esperamos 1,5 segundos antes de realizar otra consulta para respetar el límite de peticiones de la API de AEMET
time.sleep(1.5)
```

    Predicción descargada correctamente.
    Playa: 3301303
    

# Comprobación de tildes y eñes
AEMET devuelve el JSON en una codificación antigua. Si está mal interpretada,
veríamos símbolos raros como "Ã±" en vez de "ñ". Lo comprobamos imprimiendo texto.


```python
# Mostramos el principio del JSON con tildes y eñes
print(json.dumps(datos_prediccion, ensure_ascii=False, indent=2)[:800])
```

    [
      {
        "origen": {
          "productor": "Agencia Estatal de Meteorología - AEMET. Gobierno de España",
          "web": "http://www.aemet.es",
          "language": "es",
          "copyright": "© AEMET. Autorizado el uso de la información y su reproducción citando a AEMET como autora de la misma.",
          "notaLegal": "http://www.aemet.es/es/nota_legal"
        },
        "elaborado": "2026-12-06T08:51:21",
        "nombre": "Arenal de Moris",
        "localidad": -32523,
        "prediccion": {
          "dia": [
            {
              "estadoCielo": {
                "value": "",
                "f1": 120,
                "descripcion1": "muy nuboso",
                "f2": 120,
                "descripcion2": "muy nuboso"
              },
              "viento": {
                "value": "",
                "f1": 210,
                "descripcion1": "flojo",
        
    

# Conexión con Amazon S3
Cargamos las credenciales desde `.env` (así no escribimos claves en el código)
y creamos el cliente `boto3`, que es el "mando a distancia" de S3.


```python
s3 = boto3.client(
    "s3",
    aws_access_key_id=os.getenv("AWS_ACCESS_KEY_ID"),
    aws_secret_access_key=os.getenv("AWS_SECRET_ACCESS_KEY"),
    aws_session_token=os.getenv("AWS_SESSION_TOKEN"),
    region_name=os.getenv("AWS_DEFAULT_REGION"),
)

BUCKET = os.getenv("S3_BUCKET_NAME")
print("Conectado. Bucket:", BUCKET)
```

    Conectado. Bucket: datalake-turismo-bronce-caa
    

# Creación del bucket (Capa Bronce)
Un bucket es la "carpeta raíz" del Data Lake. Su nombre es único en todo el mundo.
Las "carpetas" de S3 no se crean: aparecen solas al subir un archivo con una ruta (key).


```python
region = os.getenv("AWS_DEFAULT_REGION")

try:
    if region == "us-east-1":
        s3.create_bucket(Bucket=BUCKET)
    else:
        s3.create_bucket(
            Bucket=BUCKET,
            CreateBucketConfiguration={"LocationConstraint": region},
        )
    print("Bucket creado:", BUCKET)
except s3.exceptions.BucketAlreadyOwnedByYou:
    print("El bucket ya existía, seguimos.")
```

    Bucket creado: datalake-turismo-bronce-caa
    

# Subida de catálogos desde disco (`upload_file`)
Subimos los 2 CSV sin tocarlos (formato original = Capa Bronce) a su ruta `v1/`.
Añadimos metadatos: de dónde vienen y cuándo se subieron.


```python
# Función para obtener la fecha y hora actual en formato UTC
def ahora_utc():
    return datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

# Guardamos la predicción meteorológica en S3
s3.upload_file(
    Filename=str(DATA_DIR / "playas.csv"),
    Bucket=BUCKET,
    Key="bronce/catalogos/miteco_playas/v1/playas.csv",
    ExtraArgs={"Metadata": {"source": "MITECO_OpenData", "ingestion_timestamp": ahora_utc()}},
)

# Guardamos el catálogo de códigos de playas en S3
s3.upload_file(
    Filename=str(DATA_DIR / "playas_codigos.csv"),
    Bucket=BUCKET,
    Key="bronce/catalogos/aemet_codigos/v1/playas_codigos.csv",
    ExtraArgs={"Metadata": {"source": "AEMET_Catalogo", "ingestion_timestamp": ahora_utc()}},
)
print("Catálogos subidos")
```

    Catálogos subidos
    

# Subida desde memoria (`put_object`)
El JSON de AEMET ya está en una variable de Python. Lo subimos directamente,
sin crear ningún archivo temporal. Se guarda en una partición de fecha estilo Hive.


```python
# Guardamos la predicción meteorológica en S3
ahora = datetime.now(timezone.utc)
key = (
    f"bronce/meteorologia/aemet_prediccion_playas/"
    f"year={ahora:%Y}/month={ahora:%m}/day={ahora:%d}/"
    f"pred_playa_{id_playa}_{ahora:%H%M%S}.json"
)

# Guardamos el JSON en S3 con metadatos
s3.put_object(
    Bucket=BUCKET,
    Key=key,
    Body=json.dumps(datos_prediccion, ensure_ascii=False).encode("utf-8"),
    ContentType="application/json",
    Metadata={"source": "AEMET_API", "ingestion_timestamp": ahora_utc()},
)
print("Subido:", key)
```

    Subido: bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301303_170635.json
    

# Verificación
Listamos lo subido y leemos los metadatos de un objeto para confirmar que se guardaron.


```python
# Listamos los objetos en el bucket y mostramos sus claves
resp = s3.list_objects_v2(Bucket=BUCKET)
for obj in resp.get("Contents", []):
    print(obj["Key"])

print(s3.head_object(Bucket=BUCKET, Key=key)["Metadata"])
```

    bronce/catalogos/aemet_codigos/v1/playas_codigos.csv
    bronce/catalogos/miteco_playas/v1/playas.csv
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301303_165012.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301303_170327.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301303_170453.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301303_170635.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301403_170329.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301403_170455.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301406_170331.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301406_170457.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301608_170333.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301608_170459.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301704_170335.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301704_170501.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301804_170337.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301804_170503.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301903_170339.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3301903_170505.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3302117_170341.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3302117_170507.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3302120_170343.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3302120_170509.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3302302_170345.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3302302_170511.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3302403_170347.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3302403_170513.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3302509_170349.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3302509_170515.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3303402_170351.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3303402_170517.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3303407_170353.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3303407_170519.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3303612_170355.json
    bronce/meteorologia/aemet_prediccion_playas/year=2026/month=12/day=06/pred_playa_3303612_170521.json
    {'ingestion_timestamp': '2026-12-06T17:06:35Z', 'source': 'AEMET_API'}
    

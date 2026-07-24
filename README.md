# Lenguaje-M-Explorando-el-Editor-Avanzado-de-Power-Query

let
    Origen = Csv.Document(File.Contents("C:\Users\camil\Downloads\peliculas.csv"),[Delimiter=",", Columns=6, Encoding=65001, QuoteStyle=QuoteStyle.None]),
    #"Encabezados promovidos" = Table.PromoteHeaders(Origen, [PromoteAllScalars=true]),
    #"Tipo cambiado" = Table.TransformColumnTypes(#"Encabezados promovidos",{{"codigo", Int64.Type}, {"titulo", type text}, {"fecha_estreno", type date}, {"origen_pelicula", type text}, {"entradas", Int64.Type}, {"recaudacion", Currency.Type}}),
    #"Filas filtradas" = Table.SelectRows(#"Tipo cambiado", each ([origen_pelicula] = "Nacionales")),
    //Renombre las columnas de codigo y nombre de peliculas para que sea más descriptivo//
    #"Columnas renombradas" = Table.RenameColumns(#"Filas filtradas",{{"codigo", "codigo_pelicula"}, {"titulo", "titulo_pelicula"}})
in
    #"Columnas renombradas"

¿Por qué es útil para un analista de datos entender la estructura let … in?
La estructura let ... in organiza las transformaciones de Power Query en una secuencia lógica. Cada paso utiliza el resultado del anterior y el bloque in indica cuál será el resultado final que devolverá la consulta. Comprender esta estructura facilita la lectura, el mantenimiento y la modificación del código M.

¿Qué significa que el lenguaje M sea Case Sensitive y cuál es la consecuencia práctica de ignorarlo?
El lenguaje M distingue entre mayúsculas y minúsculas. Si se escribe un nombre con una combinación distinta de mayúsculas y minúsculas, Power Query no podrá encontrar ese paso y generará un error.

¿Por qué elegiste ese dataset y qué criterios usaste para seleccionarlo?
Se seleccionó el dataset Estrenos de Cine en Argentina publicado por el INCAA porque proviene de una fuente pública oficial, está disponible en formato CSV y contiene distintos tipos de datos (texto, fechas y valores numéricos). Además, presenta una estructura adecuada para aplicar transformaciones en Power Query como cambio de tipos de datos, filtrado y renombrado de columnas.
Link de dataset: https://datos.gob.ar/dataset/incaa-estrenos-cine-argentina/archivo/incaa_2.1

# Identificación de herramientas
Para proceder a realizar la reconciliación de datos, a través de servicios y técnicas se reconocieron algunas herramientas que permiten que sea más fácil este proceso: 
* OpenRefine
* LODRefie
* OntoRefine
A continuación, se describe cada herramienta:
## OpenRefine: 
En primer lugar, es importante aclarar que OpenRefine no es un servicio de reconciliación más bien es una herramienta que define una API permitiendo la vinculación con varias bases de datos. Entonces, la API es el servicio de reconciliación y por lo tanto podemos resumir en lo siguiente: por un lado, OpenRefine y por el otro la API de reconciliación que usa. La razón principal por la que se separan es porque la API de reconciliación permite la especificación en las búsquedas mediante los atributos que ofrece: entidad, tipo, propiedad, tipo de propiedad, espacio del identificador, espacio del esquema, entre otros [https://reconciliation-api.github.io/specs/0.1/#core-concepts].
La API de reconciliación maneja fuentes de datos conciliables que pueden ser añadidos como servicios dentro de la herramienta, estos son: Wikidata, VIAF, VIVO, OpenCorporates, Bases de datos taxonómicas, Nomisma, Encuesta de artillería, FundRef. Además, maneja el formato RESTful JSON por lo que las consultas como las respuestas serán de acuerdo a este. 
Al implementar un servicio de reconciliación se obtiene una respuesta con los siguientes párametros en formato JSON: name, identifierSpace, schemaSpace, y view. 
Un servicio de reconciliación se lo define en otras palabras como un “proceso semiautomático”, puesto que mucha de las veces se requiere el juicio humano. 
OpenRefine sigue un flujo de proceso de la siguiente manera: 
1.	Identificados la columna con los datos a conciliar.
2.	Se selecciona el servicio de reconciliación y se selecciona “Empezar reconciliación”. Un ejemplo breve de servicio de reconciliación es el “Servicio de reconciliación de Wikidata”. 
3.	Se evidenciará el resultado de la reconciliación de dos maneras: mediante una celda con la que se ha coincidido exitosamente o mediante algunos candidatos resultado de la reconciliación. 
OpenRefine es una herramienta que es fácil de manejar en el proceso de vincular data, sin exponer lo que realiza por atrás la API de reconciliación.
…
## LODRefine: 
De la misma forma, se identificaron técnicas que a su manera también permiten la reconciliación de datos. 
### Propuesta
La reconciliación de datos a través de servicios facilita la vinculación con data de la nube de LOD. Del capítulo anterior se rescata el desarrollo de aplicaciones que realizan la integración de datos en el que se determina de que fuente desea obtener la data y la vincula con sus propios datos.
Para el desarrollo de cualquier aplicación que tenga la intención de consumir datos de esta nube y sobretodo con el propósito de extender su data, los servicios o técnicas que se puedan identificar pueden ser de gran ayuda. 
De acuerdo con los objetivos se plantea enriquecer un conjunto de datos mediante servicios y/o técnicas de reconciliación. Para ello se hará uso de la herramienta OpenRefine que proporciona servicios propios con endpoints y facilita de una manera fácil la vinculación con datos LOD. Otras herramientas que pueden ser útiles de la misma manera, pero solo con el repositorio DBpedia es GraphDB, pero como ya se lo mencionó sólo se limita a un repositorio. 
LODRefine es una herramienta de la que se puede reconocer que se han realizado trabajos para extensión de datos, sin embargo, la información sobre ella no es actual, por ello se ha descartado.
### Alcance
Para el trabajo de titulación se usará la herramienta OpenRefine y datos de prueba para comprobar las técnicas y/o servicios de reconciliación. La data que se someterá a OpenRefine será de cualquier información con la condición que esté en formato RDF y se comprobará los resultados a través de pruebas para corroborar que se alcanza con los objetivos principales (reconciliación y extensión).  
### Justificación
Como ya se lo explicó la herramienta OpenRefine es la más completa para reconciliar información. Al contar con servicios con endpoints incluidos permite que el usuario sólo seleccione el endPoint del que se procederá a obtener la información contra la entidad a la que haya seleccionado hacer la reconciliación.  

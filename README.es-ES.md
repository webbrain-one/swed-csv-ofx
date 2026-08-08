

# swed-csv-ofx
El propósito de esta aplicación es importar tu extracto de cuenta bancaria a la aplicación [You Need a Budget](https://www.youneedabudget.com/) (también conocida como YNAB).
La versión funcional está desplegada [aquí](https://swed-ynab.herokuapp.com/), siéntete libre de usarla si lo deseas. 
Todas las conversiones se realizan en el navegador, por lo que tus datos no saldrán de tu computadora.

Para usarlo, sigue estos pasos:
1. Exporta tu extracto de cuenta a un archivo CSV
2. Abre el archivo CSV con esta herramienta
3. Descarga el archivo OFX
4. Importa el archivo OFX descargado a YNAB.

Actualmente funciona con los formatos CSV de LTSwedbank, Revolut y N26. El formato se detecta automáticamente.

## Cómo desarrollar
Inicia Docker: `docker run -p 8001:8001 -it -v $(pwd):/home/boot/repo docker.io/zhilvis/boot-base bash`, inicia boot en modo de desarrollo: `cd /home/boot/repo;boot dev`

Abre el navegador con `http://localhost:8001/` una vez que el entorno haya comenzado

## Conversión de CAMT.53 a CSV
`xsltproc camt2csv.xsl <statement.xml> > statement.csv`

# Zasclip · descargas

Aquí se descarga **Zasclip**, el programa que convierte tus clips de juego en Shorts verticales y carruseles con la marca de tu canal. Corre en tu PC.

Página: **https://zazclip.vercel.app**

Este repositorio solo guarda el instalador. El código del programa no está aquí.

## Cómo instalarlo

1. Instala [Docker Desktop](https://www.docker.com/products/docker-desktop/) (gratis) y ábrelo una vez.
2. En [Releases](../../releases/latest), descarga `zasclip-<versión>.zip` y descomprime **todo** el .zip en una carpeta que no vayas a borrar.
3. Doble clic en **Iniciar Zasclip**: se abre solo en tu navegador.

Si Windows avisa que el archivo viene de internet, elige "Más información" y luego "Ejecutar de todas formas". Las instrucciones completas están en `LEEME.txt`, dentro del .zip.

Sin licencia funciona como **versión de prueba**: los videos llevan la marca "Versión de prueba" y el Director IA hace 5 propuestas. La licencia se compra en la página.

## Verifica el archivo

Cada versión trae su huella SHA-256 en las notas y en un archivo `.sha256`. En PowerShell:

```powershell
Get-FileHash .\zasclip-0.6.0.zip -Algorithm SHA256
```

Tiene que dar exactamente el mismo número. Si no coincide, no lo abras y escríbenos.

## Soporte

support@agentredy.com

Al usar Zasclip aceptas los términos que vienen en `TERMINOS.txt`, dentro del .zip.

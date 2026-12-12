PUBLICAR FOXITO DESDE GITHUB.COM

1. Descomprime este ZIP. En GitHub.com crea un repositorio vacío llamado foxito con Add a README, para tener la rama main. Con GitHub Free, el repositorio de Pages debe ser público.
2. En el repositorio, pulsa Add file > Upload files. Arrastra juntas las carpetas public, pck y wasm. Deben quedar visibles en la raíz del repositorio. Pulsa Commit changes y guarda en main.
3. En Settings > Pages, elige GitHub Actions en el campo Source.
4. Vuelve a Code y pulsa Add file > Create new file. Escribe .github/workflows/publicar.yml como nombre. Abre publicar-workflow.txt en el Bloc de notas, copia todo su contenido y pégalo en el editor de GitHub. Pulsa Commit changes y guarda en main.
5. Abre Actions y espera a que Publicar Foxito en GitHub Pages termine en verde. Si no empezó, entra en ese flujo y pulsa Run workflow.
6. En Settings > Pages, usa Visit site para abrir el juego y copia ese enlace para compartirlo.

Abre el enlace publicado para jugar. Si haces doble clic en index.html, el navegador abre el archivo local y no puede descargar los componentes del juego. Este paquete contiene la compilación web y el archivo de publicación.

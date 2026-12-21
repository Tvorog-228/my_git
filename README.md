# MyGit

Una versión mínima de Git escrita en PHP, hecha para aprender PHP y entender cómo funciona Git por dentro.

Las instrucciones de implementación las he seguido del tutorial [B&L Git With PHP (Build And Learn Git With PHP)](https://omar-ahmed-elshiekh.github.io/git-php-doc-website/), de Omar A. Elshiekh.

> Proyecto de aprendizaje: no está pensado para uso real.

## Requisitos

- PHP 8.0 o superior (usa `str_starts_with`)
- Extensión `zlib` (para `gzcompress` / `gzuncompress`)

## Uso

Desde la carpeta del proyecto que quieras versionar:

```bash
php index.php <comando> [argumentos]
```

o, si el archivo tiene permisos de ejecución (`chmod +x index.php`):

```bash
./index.php <comando> [argumentos]
```

## Comandos

| Comando | Descripción |
|---|---|
| `init` | Crea el repositorio (`.mygit/`) con `objects`, `refs`, `HEAD` e `index` |
| `hash_object <archivo> [1]` | Calcula el hash SHA-1 de un archivo; con el segundo argumento lo guarda como objeto `blob` |
| `cat_file <hash>` | Muestra el contenido de un objeto guardado |
| `add <rutas...>` | Añade archivos o carpetas al índice (staging) |
| `ls_files [-s]` | Lista los archivos del índice; con `-s` muestra modo, tipo y hash |
| `write_tree` | Crea un objeto `tree` a partir del índice |
| `ls_tree [--name-only] <hash>` | Lista el contenido de un objeto `tree` |
| `commit -m "mensaje"` | Crea un commit con el árbol actual y enlaza con el commit padre |
| `log` | Muestra el historial de commits desde `HEAD` |

## Ejemplo

```bash
php index.php init
echo "hola" > a.txt
php index.php add a.txt
php index.php commit -m "primer commit"
php index.php log
```

## Cómo funciona

- Todo se guarda dentro de `.mygit/`.
- Los objetos (`blob`, `tree`, `commit`) se almacenan en `.mygit/objects/<2 primeros caracteres del hash>/<resto del hash>`, comprimidos con zlib y con la cabecera `<tipo> <tamaño>\0`, igual que en Git.
- El índice (`.mygit/index`) es un archivo de texto con una línea por archivo: `modo tipo hash ruta`.
- `HEAD` apunta a `refs/heads/main`, que guarda el hash del último commit.

## Limitaciones

- El `tree` es plano: no crea árboles anidados para las subcarpetas.
- Solo existe la rama `main`.
- El autor del commit está fijado en el código.
- Las rutas con espacios pueden dar problemas.
- No hay `status`, `diff`, `branch`, `checkout`, etc.

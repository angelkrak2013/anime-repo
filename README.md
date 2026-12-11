<div align="center">

# AngelKrak · Extensiones de anime

Catálogo de extensiones de anime para **Aniyomi, Anikku, Animiru** y forks compatibles.

| Instalar en Aniyomi | Instalar en Anikku | Build |
|:---:|:---:|:---:|
| [![Instalar](https://img.shields.io/badge/Toca%20para%20instalar%20el%20repo-gray?style=flat&labelColor=red)](https://intradeus.github.io/http-protocol-redirector/?r=aniyomi://add-repo?url=https://raw.githubusercontent.com/angelkrak2013/anime-repo/repo/index.min.json) | [![Instalar](https://img.shields.io/badge/Toca%20para%20instalar%20el%20repo-gray?style=flat&labelColor=red)](https://intradeus.github.io/http-protocol-redirector/?r=anikku://add-repo?url=https://raw.githubusercontent.com/angelkrak2013/anime-repo/repo/index.min.json) | [![CI](https://github.com/angelkrak2013/anime-extensions/actions/workflows/build_push.yml/badge.svg)](https://github.com/angelkrak2013/anime-extensions/actions/workflows/build_push.yml) |

**Distribución gratuita.** Nadie debería cobrarte por instalar o actualizar estas extensiones.

</div>

## Cómo instalar

### Opción 1: con un toque (Android)

Abre esta página desde el navegador de tu celular y toca el botón **Instalar** de tu app (Aniyomi o
Anikku) en la tabla de arriba. Si la app no se abre o no reconoce el enlace, usa la opción 2.

### Opción 2: copiar y pegar la URL

1. Abre la app y ve a **Más → Ajustes → Explorar → Repositorios de extensiones**
   *(en Anikku y algunos forks se llama **Repositorios de extensiones de anime**)*.
2. Toca **Agregar** (`+`) y pega esta URL:

```text
https://raw.githubusercontent.com/angelkrak2013/anime-repo/repo/index.min.json
```

3. Confirma y ve a **Explorar → Extensiones** para instalar las fuentes que quieras.

<details>
<summary>¿Tu app usa el formato nuevo? Usa <code>index.pb</code></summary>

Las versiones recientes de Aniyomi y algunos forks aceptan el índice en Protobuf:

```text
https://raw.githubusercontent.com/angelkrak2013/anime-repo/repo/index.pb
```

</details>

<details>
<summary>Descargar el APK de una sola extensión</summary>

Cada extensión es un `.apk` que se instala sobre una app compatible; por sí solo no reproduce nada.
Están en la carpeta [`apk/`](apk/) de esta rama (`repo`) y en la [lista web](index.html).

</details>

## Qué son las extensiones

- **El catálogo es solo una lista:** agregar el repositorio no instala nada; tú eliges qué fuentes
  instalar desde la pestaña de extensiones.
- **Cada extensión conecta la app con un sitio:** buscan, listan episodios y resuelven los servidores
  de video de sitios públicos de terceros.
- **Actualizaciones:** cuando se publica una versión nueva, aparece en la pestaña de extensiones al
  actualizar la lista.

## Qué incluye

Todo el catálogo de [Yūzōnō](https://github.com/yuzono/anime-extensions), que se sincroniza a diario,
más extensiones propias en español y extensiones de otras comunidades (Project Nox en portugués,
salmanbappi en inglés, bengalí, hindi y multi-idioma). La lista completa y sus créditos están en el
[README del código fuente](https://github.com/angelkrak2013/anime-extensions#qué-es-este-repositorio).

> [!NOTE]
> Este catálogo usa su propia firma, distinta de la de Yūzōnō. Si ya tienes instalada una extensión
> desde otro repositorio, desinstálala antes de instalar la de aquí; Android no deja actualizar un APK
> firmado con otra llave.

## Información técnica

| | |
|---|---|
| **Código fuente** | [angelkrak2013/anime-extensions](https://github.com/angelkrak2013/anime-extensions) |
| **Compilación** | GitHub Actions (`build_push.yml`) compila, firma y publica cada cambio de `master` |
| **Índices** | `index.pb` (Protobuf del esquema de Aniyomi), `index.json` e `index.min.json` (clientes antiguos) |
| **`repo.json`** | Nombre del catálogo, huella de la llave y enlace a `index.pb` |
| **Huella SHA-256 de la firma** | `f52fad6b99bed5c018d195ee4b92bc427403555572ff550f698f6de2cc9d4f2c` |
| **Espejo** | [codeberg.org/AngelKrak/anime-repo](https://codeberg.org/AngelKrak/anime-repo) |

## Reportar problemas

¿Una extensión dejó de funcionar o quieres pedir una fuente nueva? Abre un issue en
[angelkrak2013/anime-extensions](https://github.com/angelkrak2013/anime-extensions/issues).

## Créditos

- [Yūzōnō](https://github.com/yuzono/anime-extensions) y [Aniyomi](https://github.com/aniyomiorg):
  base del código, API de extensiones e infraestructura.
- [Project Nox](https://github.com/ProjectNox-org/anime-fonte-extensoes) y
  [salmanbappi](https://github.com/salmanbappi/sb-extensions-source): extensiones portadas.
- Tachiyomi, Keiyoushi, Javier Tomás y todos los que contribuyeron al ecosistema.

## Aviso legal

Este proyecto no tiene relación con los proveedores de contenido y no aloja ni retransmite ningún video.
No está afiliado a Aniyomi, Anikku ni Animiru: no pidas ayuda sobre estas extensiones en sus canales
oficiales. El código se distribuye bajo la licencia Apache 2.0 ([`LICENSE`](LICENSE)).

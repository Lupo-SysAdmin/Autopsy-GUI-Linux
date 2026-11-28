[![English](https://img.shields.io/badge/Language-English-39D3C5?style=for-the-badge)](BUILD.md)

[Leer en español](#español-latinoamericano)

# Build and release / Construcción y publicación

## American English

Release-specific fixes: the 4.23.1 ZIP contains TSK classes with class-file major version 65 (Java 21), even though the upstream installation script says Java 17. This integration therefore bundles Java 21. The TSK 4.15.0 source tarball also omits `tsk/pool/tsk_lvm.hpp`; the unchanged header from the same official tag is provided in `packaging/upstream/` under its original CPL-1.0 license.

The TSK JAR is modified by adding `NATIVELIBS/amd64/linux/libtsk_jni.so` and a modification notice; upstream Java classes are retained. Its loader requires this embedded location. `LD_LIBRARY_PATH` resolves the private `libtsk.so` dependency. The launcher gives JNI a private cache directory. `etc/autopsy.conf` is adjusted to remove the Windows-relative JRE location and development profile name.

1. Review `versions.lock.json`. Upstream ZIP/source/runtime checksums are pinned from official release metadata. Update all compatible components together; never silently resolve `latest` during a build.
2. Build in `packaging/Dockerfile` (Ubuntu 24.04 amd64). `build-native.sh` compiles TSK and JNI; it uses the official ZIP's matching Java JAR to avoid an uncontrolled Maven dependency resolution.
3. `package.py` extracts the ZIP, removes standalone Windows binary extensions, installs private native libraries/runtime under `/opt/autopsy-gui`, and writes the desktop launcher. It retains upstream notices. Native dependencies are calculated with `dpkg-shlibdeps`. Inspect `build/shlibdeps.log`; private TSK/JVM libraries may lack distro metadata, but unresolved external libraries must be fixed.
4. Run package checks and the native test in `tests/NativeSmoke.java`. Test GUI startup and real ingest separately. There are no post-install downloads or package-manager calls from maintainer scripts.
5. Test clean installation, upgrade, removal, and coexistence with legacy Autopsy on each target distribution. Dependency ABI differences may require separate builds. Do not label an untested OS supported.
6. Publish a stable release only after all required validation passes and the source/notice bundle is verified. Upload all `dist/` files, including sources. Attach build logs, dependency inventory, checksums, and the release commit. Signing releases is recommended; hashes alone are not signatures.

GitHub Actions builds on manual dispatch and pushes to `main`; it runs the full container suite and uploads QA evidence only. Binary release publication is a separate step and must include the corresponding source assets. It does not publish a release or push changes. Native dependencies come from the builder's distro. Build source is repeatable, but OS dependencies/container tags are not immutable snapshots.

## Español latinoamericano

Correcciones específicas: el ZIP 4.23.1 contiene clases TSK con versión de bytecode 65 (Java 21), aunque el instalador de upstream indica Java 17. Por eso esta integración incluye Java 21. Las fuentes comprimidas de TSK 4.15.0 también omiten `tsk/pool/tsk_lvm.hpp`; se incluye el encabezado sin cambios del mismo tag oficial en `packaging/upstream/`, con su licencia CPL-1.0 original.

Se agrega `NATIVELIBS/amd64/linux/libtsk_jni.so` al JAR de TSK junto con un aviso de modificación, conservando las clases Java originales. Su cargador exige esa ubicación interna. `LD_LIBRARY_PATH` resuelve `libtsk.so` privado y el lanzador asigna una caché privada para JNI. También se ajusta `etc/autopsy.conf` para retirar la ruta relativa del Java de Windows y el nombre del perfil de desarrollo.

1. Revisa `versions.lock.json`. Los hashes provienen de metadatos oficiales. Actualiza Autopsy, TSK y Java de manera coordinada; no resuelvas `latest` durante la construcción.
2. Construye con `packaging/Dockerfile`, basado en Ubuntu 24.04 amd64. Se compilan TSK/JNI y se utiliza el JAR correspondiente del ZIP, evitando descargar dependencias Maven sin control.
3. `package.py` retira binarios Windows independientes, coloca bibliotecas y Java privados en `/opt/autopsy-gui`, conserva avisos e instala el lanzador. Calcula dependencias con `dpkg-shlibdeps`. Revisa `build/shlibdeps.log`: las bibliotecas privadas pueden carecer de metadatos Debian, pero las dependencias externas faltantes deben resolverse.
4. Ejecuta los controles del paquete y `tests/NativeSmoke.java`. Prueba apertura gráfica e ingestión por separado. No se descarga ni compila software durante la instalación del paquete.
5. Verifica instalación limpia, actualización, desinstalación y convivencia con Autopsy antiguo en cada distribución. Diferencias de ABI pueden requerir compilaciones separadas. No declares compatible un sistema sin probarlo.
6. Publica una versión estable únicamente cuando las pruebas requeridas y el paquete de fuentes/avisos estén verificados. Adjunta todos los archivos de `dist/`, fuentes incluidas, además de logs, inventario de dependencias, hashes y commit. Los hashes no sustituyen una firma.

GitHub Actions construye manualmente o al hacer push a `main`. Ejecuta la suite completa y adjunta solo evidencias de QA. La publicación binaria es un paso separado y debe incluir los archivos de fuentes correspondientes. No publica releases ni modifica el repositorio. Los repositorios del sistema y la etiqueta del contenedor no son snapshots inmutables.

## SevenZip and source bundles / SevenZip y archivos de fuentes

`build-sevenzip.sh` builds the matching Sleuth Kit fork with the pinned build-only Temurin 8 JDK and C++98, runs all 17 upstream test groups serially, and verifies 76 identical Java classes. The application continues to run under Temurin 21. `bundle-third-party.py` verifies every source/redistributable hash. Embedded notices are collected without altering their text. See `third-party-sources.lock.json` and the redistribution record.

`build-sevenzip.sh` compila el fork correspondiente con Temurin 8 fijado exclusivamente para construcción y C++98. Ejecuta los 17 grupos de pruebas de forma secuencial y verifica 76 clases Java idénticas. La aplicación sigue utilizando Temurin 21. `bundle-third-party.py` verifica los hashes de fuentes y redistribuibles; los avisos se conservan sin cambios.

The build creates the SevenZip API JAR before parallel native/test compilation because upstream omits that dependency from the test target. La construcción genera primero el JAR de la API antes de compilar los demás objetivos en paralelo, porque upstream omite esa dependencia en las pruebas.

## Descargas de CI y cambios de documentación

CI reutiliza una caché de descargas identificada por ambos archivos de versiones fijadas. Cada archivo se vuelve a verificar con su SHA-256 antes de construir. Las descargas verificadas se guardan antes de compilar, para conservarlas aunque falle una etapa posterior. No se recuperan paquetes compilados desde esta caché.

Las descargas permiten ocho reintentos ante errores transitorios (incluido HTTP 429), con esperas exponenciales de curl y respeto de Retry-After. El tiempo de conexión es de 30 segundos; la ventana de reintentos y cada solicitud se limitan a 600 segundos. Un fallo de descarga o de hash sigue deteniendo el trabajo.

Los pushes y pull requests que solo cambian archivos Markdown README/CHANGELOG/THIRD_PARTY de la raíz, Markdown dentro de docs/ o README de packaging/upstream/ no reconstruyen el paquete. Los cambios de código, empaquetado, versiones fijadas, avisos de licencia y workflows mantienen la validación. workflow_dispatch permite ejecutarla manualmente incluso para cambios de documentación.

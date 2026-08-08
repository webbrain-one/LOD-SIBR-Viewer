

# Visor LOD en tiempo real para LetsGo

## LetsGo: Modelado y renderizado de garajes a gran escala mediante primitivas gaussianas asistidas por LiDAR
<!-- Jiadi Cui*, Junming Cao*, Fuqiang Zhao*, Zhipeng He, Yifan Chen, Yuhui Zhong, Lan Xu, Yujiao Shi, Yingliang Zhang†, Jingyi Yu† -->

[Página del proyecto](https://zhaofuq.github.io/LetsGo/) | [Artículo](https://arxiv.org/pdf/2404.09748) | [Video](https://www.youtube.com/watch?v=fs42UBKvGRw) | [Visor LOD (SIBR)](https://zhaofuq.github.io/LetsGo/) | [Visor Web](https://zhaofuq.github.io/LetsGo/) | [Conjunto de datos GarageWorld](https://zhaofuq.github.io/LetsGo/) <br>


## Configuración

**Nota**: La versión actual es solo para *Windows 10*. 

#### Instalar requisitos

- [**Visual Studio 2019**](https://visualstudio.microsoft.com/fr/downloads/)
- [**Cmake 3.16+**](https://cmake.org/download)
- [**7zip**](https://www.7-zip.org)
- [**Python 3.8+**](https://www.python.org/downloads/) para los scripts de instalación de shaders y scripts de preprocesamiento de datos
- [**Doxygen 1.8.17+**](https://www.doxygen.nl/download.html#srcbin) para la documentación
- [**CUDA 10.1+**](https://developer.nvidia.com/cuda-downloads) y [**CUDnn**](https://developer.nvidia.com/cudnn) si los proyectos lo requieren

Asegúrate de que Python, CUDA y Doxygen estén en el PATH


#### Clonar el repositorio

Verifica la rama principal de este repositorio:
  
```sh
## a través de HTTPS
git clone https://github.com/zhaofuq/LOD-SIBR-Viewer.git -b main
## a través de SSH
git clone git@github.com:zhaofuq/LOD-SIBR-Viewer.git -b main
```


#### Compilación

```sh
cd LOD-SIBR-Viewer
cmake . -B build
cmake --build build --target install --config RelWithDebInfo
```

## Ejecutar un ejemplo
Para más detalles, consulta la documentación oficial: http://sibr.gitlabpages.inria.fr
Ejecuta nuestro Visor LOD para Gaussianos Multi-Resolución utilizando: 
```sh
./install/bin/SIBR_gaussianViewer_app_rwdi.exe  -m <ruta al modelo letsgo> 
--render-mode lod 
```
y nuestros archivos de modelo están estructurados de la siguiente manera:
```sh
{exp-name}/
cfg_args
camera.json
point_cloud/iteration_xxx:
  --level_0.ply
  --level_1.ply
  ...
```

O ejecuta el Visor Gaussianos original, usando:
```sh
./install/bin/SIBR_gaussianViewer_app_rwdi.exe -m <ruta al modelo gaussianos> --render-mode gaussian
```
# Cita
Si nuestro código o artículo te resulta útil, considera citarlo:
<section class="section" id="BibTeX">
  <div class="container is-max-desktop content">
    <pre><code>@article{cui2024letsgo,
        title={LetsGo: Large-Scale Garage Modeling and Rendering via LiDAR-Assisted Gaussian Primitives},
        author={Jiadi Cui, Junming Cao, Fuqiang Zhao, Zhipeng He, Yifan Chen, Yuhui Zhong, Lan Xu, Yujiao Shi, Yingliang Zhang, Jingyi Yu},
        journal={arXiv preprint arXiv:2404.09748},
        year={2024}
    }
</code></pre>
  </div>
</section>

## Solución de problemas

#### Errores y Problemas

Rastrearemos los errores y problemas a través de la interfaz de Issues en gitlab. Gitlab de Inria no permite la creación de cuentas externas, así que si tienes un problema/error por favor envía un correo a <code>sibr@inria.fr</code> y crearemos una cuenta de invitado o crearemos el issue por nuestra cuenta.

#### Cmake se queja sobre la versión

si eres el primero en usar una versión muy reciente de Cmake, tendrás que actualizar `CHECKED_VERSION` en el `CmakeLists.txt` raíz.

#### Error inusual de OpenCV

probablemente seleccionaste el compilador de 32 bits en Cmake-gui.

#### `Cmd.exe failed with error 009` o similar

asegúrate de que Python esté instalado y en el path. 

#### `BUILD_ALL` o `INSTALL` fallan debido a un proyecto que realmente no necesitas

compila e instala cada proyecto por separado seleccionando los objetivos (targets) adecuados.

#### Error en los encabezados de CUDA bajo Visual Studio 2019

asegúrate de que CUDA >= 10.1 (la primera versión que soporta VS2019) esté instalado.

# Agradecimientos

**SIBR** es un Sistema de Renderizado Basado en Imágenes.  
Está construido alrededor de *sibr-core* en este repositorio y varios *Projects* que implementan artículos de investigación publicados.  
Para una documentación más completa, consulta aquí: [Documentación de SIBR](https://sibr.gitlabpages.inria.fr) 
  
Este repositorio del **núcleo de SIBR** proporciona:
- un Renderizador Basado en Imágenes básico
- una implementación por píxel de Lumigraph no Estructurado (ULR)
- varias herramientas y pipelines de conjuntos de datos para procesar imágenes de entrada

```
@misc{sibr2020,
   author       = "Bonopera, Sebastien and Esnault, Jerome and Prakash, Siddhant and Rodriguez, Simon and Thonat, Theo and Benadel, Mehdi and Chaurasia, Gaurav and Philip, Julien and Drettakis, George",
   title        = "sibr: A System for Image Based Rendering",
   year         = "2020",
   url          = "https://gitlab.inria.fr/sibr/sibr_core"
}
```

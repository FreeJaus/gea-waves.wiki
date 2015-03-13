Welcome to the gea-waves wiki!

_OBJETO Y ANÁLISIS PREVIO_

Representar olas en un tanque (generando el movimiento de la masa del fluido mediante una pala) y la interacción de estas con un modelo de aprovechamiento de energía olamotriz, el de Columna Oscilante de Agua _(Oscillating Water Column, OWC)_. Para ello se analizará la masa de agua dentro de la cámara así como el efecto de la presión de aire. 

Se experimentará en el laboratorio para calibrar y validar el modelo, además de llevar a cabo un análisis computacional donde se convergerán los resultados a los experimentales.

Se intentará en la medida de lo posible que los programas utilizados sean de libre uso, compartidos y replicables. Por ello el software que se empleará para el cálculo computacional (Computational Fluid Dinamics, CFD) será el **OpenFOAM**, bajo la licencia: _[[it is produced by OpenCFD Ltd and is freely available and open source, licensed under the GNU General Public Licence|http://www.openfoam.com/legal/licence.php]]_ 

Para más información sobre el programa:
  
_[[OpenFOAM is a free, open source CFD software package developed by OpenCFD Ltd at ESI Group and distributed by the OpenFOAM Foundation|http://www.openfoam.com/]]_

De entre la información encontrada entorno al OpenFOAM hay que destacar el desarrollo personalizado por:

* **IHFOAM**: software actual y ampliamente utilizado, desarrollado a partir del OpenFOAM por la Universidad de Cantabria, enfocado a la generación de olas y absorción de las mismas.

   * [[ihfoam.ihcantabria.com|http://ihfoam.ihcantabria.com/]]: _"What makes IHFOAM 2.0 different from the rest of solvers is a wide collection of boundary conditions which handle wave generation and active absorption at the boundaries."_

  * [[Pablo Higuera|http://www.ihcantabria.com/es/personal-ih/item/586-pablo-higuera]], [[phicau|https://github.com/phicau]], mantenedor del repositorio [[IHFOAM en GitHub|https://github.com/phicau/IHFOAM]]
    * [[https://www.linkedin.com/groups/IHFOAM-4548979?home=&gid=4548979]]
    * [[Grupo en LinkedIn de antiguos alumnos del IHCantabria|https://www.linkedin.com/groups/Antiguos-Alumnos-IHCantabria-4506706?trk=myg_ugrp_ovr]]

* **Totalslim**: enfocado a los diseños industriales y en particular a los _"motorsports"_ y automoción aerodinámica. 

   * [[http://www.totalsim.us/company]]

* **OpenFOAM** : [[Run-time post-processing|http://hmf.enseeiht.fr/travaux/projnum/content/openfoam-run-time-post-processing]], trabajo realizado por tres alumnos de la escuela pública de ingeniería [[INP ENSEEIHT|http://www.enseeiht.fr/fr/l-inp-enseeiht.html]], y publicado dentro del área: _"Formation d'ingénieurs en
Hydraulique et Mécanique des Fluides"_. 

**MASTER** relacionado al que podría optarse para profundizar en la temática y manejo de los programas.
 
 * [[Máster Universitario en Gestión Integrada de Zonas Costeras|http://www.unican.es/WebUC/catalogo/planes/detalle_od.asp?id=44&cad=2014]] 

_SIMULACIÓN_

Para comenzar con el cálculo computacional de los casos se usará un portátil con procesador Intel "Core i7-4510U", RAM de 8GB, disco duro de 1TB y tarjeta gráfica integrada Geforce 820M de 2GB de memoria.    

Dado que el sistema operativo que contiene el ordenador es un Windows 8.1 y el OpenFOAM está pensado para ejecutarse en Linux, aunque exista la posibilidad de ser instalado directamente se descarta por su complejidad y para evitar posibles fallos. Entonces, de entre las alternativas halladas para instalar el software OpenFOAM se opta por instalar una máquina virtual: [[http://www.osboxes.org/]]

Tras buscar el Linux más adecuado, visto que Lubuntu es compatible con dicho programa, se elige la versión de **Lubuntu 14.04**.

De entre las diferentes versiones del OpenFOAM, como posteriormente se quiere implementar el IHFOAM, por recomedación del desarrollador principal, se lleva a cabo la instalación del **OpenFOAM 2.2.2** siguiendo los pasos del siguiente enlace:
  
  1. [[Instalación de OpenFOAM en Ubuntu (14.04)|https://openfoamwiki.net/index.php/Installation/Linux/OpenFOAM-2.2.2/Ubuntu]]. Para poder visualizar los resultados se debe completar la instalación con los paquetes de Third Party y así obtener el software de ParaView 3.12.0, compatible con OpenFOAM.

  2. Descargar el archivo desde el respositorio de GitHub: [[https://github.com/OpenFOAM/OpenFOAM-2.2.x]]

En caso de querer descargar y compilar la última versión de OpenFOAM:

   * [[http://www.openfoam.org/download/git.php]]

  3. Para aprender a utilizarlo, se dispone de una guía online: [[http://www.openfoam.org/docs/user/index.php]]

Así mismo para entender el manejo del software ParaView que permite visualizar los resultados de geometría, mallado y simmulación del fluido:

[[http://www.bu.edu/tech/support/research/training-consulting/online-tutorials/paraview/]]

Para la instalación del **IHFOAM** el procedimiento es parecido:

  1.  _[[Detailed instructions on how to download, compile and run the code can be found in the following wiki site|http://openfoamwiki.net/index.php/Contrib/IHFOAM]]_

  2.  _[[The source code can be accessed at GitHub|https://github.com/phicau/IHFOAM]]_

  3.  _[[Documentation files and tutorials, also for free, when you register|http://ihfoam.ihcantabria.com/source-download/]]_

También se dispone de una guía online para comprender con más detalle cada paso: [[http://openfoamwiki.net/index.php/Contrib/IHFOAM]]

Para implementar una geometría diferente se encontró la compatibilidad entre OpenSCAD - Blender - OpenFOAM.

**OpenSCAD**: permite exportar geometrías en formato .stl, además de usar la licencia _[[GNU GPL|http://es.wikipedia.org/wiki/GNU_General_Public_License]]_ y se trata del programa que habitualmente es utilizado para llevar a cabo impresiones en 3D.

Para entender su manejo se puede acceder a la guía publicada en: [[OpenSCAD User Manual|http://www.openscad.org/documentation.html]]

Para los usuarios que no tengan amplios conocimientos en la programación se recomienda consultar el artículo publicado por [[Jeremie Francois|https://plus.google.com/u/0/+JeremieFrancois/posts]]:

  * [[http://www.tridimake.com/2014/09/how-to-use-openscad-tricks-and-tips-to.html]]

En un blog independiente sobre las mejoras en el diseño 3D, diseñadores 3D y tecnología _FDM_: _[[3D printer improvements. From the community for the community, mostly via a heavily modified Ultimaker|http://www.tridimake.com/]]_

**Blender**: Se puede importar la geometría creada en OpenSCAD importando el archivo .stl, así mismo, de entre las opciones para compatibilizarlo con OpenFOAM: [[SwiftBlock y SwiftSnap|https://openfoamwiki.net/index.php/Blender]], se selecciona el segundo ya que es capaz de crear el [[diccionario _snappyHexMeshDict_ lo que le permite al usuario tener total control sobre las características de cada línea donde se detalla la malla, resolución, denominación, etc.|https://openfoamwiki.net/index.php/Contrib/SwiftSnap]]

Para ello se debe descargar el paquete de [[GitHub|https://github.com/nogenmyr/swiftSnap.git]] y añadirlo en Blender para que este automáticamente genere los paquetes complementarios.

* Amplia información sobre el funcionamiento de Blender:

[[http://wiki.blender.org/index.php/Doc:ES/2.4/Books/Essential_Blender]]

* Trabajo sobre el desarrollo de un tutorial de Blender, realizado por tres alumnos de la Universidad de Coruña en la especialidad de Tecnologías de la Información y las Comunicaciones:

[[http://sabia.tic.udc.es/gc/Contenidos%20adicionales/trabajos/Tutoriales/blender/cuatro_dos.html]]

* Curso Básico de Blender por el Dr. Carlos González Morcillo Profesor Titular de la Escuela Superior de Informática Universidad de Castilla-La Mancha y Blender Foundation Certified Trainer:

[[http://www.esi.uclm.es/www/cglez/fundamentos3D/02.01.Introduccion.html]]

* También Wikilibros (Libros libres para un mundo libre) contiene información sobre el manejo de Blender:

[[http://es.wikibooks.org/wiki/Blender_3D:_novato_a_profesional/Detallando_una_persona_simple_1]]

**IH2VOF**: [[solves the two-dimensional wave flow for hybrid domains in a coupled NS-type equation system, at the clear-fluid region (outside the porous media) and inside the porous media by the resolution of the Volume-Averaged Reynolds Averaged Navier-Stokes (VARANS) equations. Turbulence is modelled using a k-ε model for both the clear-fluid region and the porous media region.|http://ih2vof.ihcantabria.com/]]
 
* IH2VOF features a bilingual [[GUI|http://ih2vof.ihcantabria.com/gui]] (English/Spanish) which integrates the whole working methodology in an all-in-one environment. 
  
Artículos relacionados:

  * Ocean Engineering  Volume 76, 15 January 2014, Pages 65–74: [[Time-domain modeling of a fixed detached oscillating water column towards a floating multi-chamber device|http://www.sciencedirect.com/science/article/pii/S0029801813004253#]] 
  * Coastal Engineering  Volume 83, January 2014, Pages 259–270: [[Three-dimensional interaction of waves and porous coastal structures using OpenFOAM®. Part II: Application|http://www.sciencedirect.com/science/article/pii/S0378383913001464]]
  * Ocean Engineering  Volume 88, 15 September 2014, Pages 91–109: [[Numerical investigation of wave–structure interaction using OpenFOAM|http://www.sciencedirect.com/science/article/pii/S0029801814002169]]
  * [[How to use Openscad (1), tricks and tips to design a parametric 3D object|http://www.tridimake.com/2014/09/how-to-use-openscad-tricks-and-tips-to.html]]
  
_EXPERIMENTACIÓN_


El trabajo de fin de carrera desarrollado por dos estudiantes de Ingeniería Superior Civil y Medioambiental de la Universidad de Wisconsin Madison, muestra una manera sencilla de experimentar el funcionamiento de la Columna Oscilante de Agua y de la Turbina Wells:

* [[OWC + turbina Wells-http://owcwaveenergy.weebly.com/our-demonstrations.html]]

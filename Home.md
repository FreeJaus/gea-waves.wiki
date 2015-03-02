Welcome to the gea-waves wiki!

* OBJETO

Representar olas en un tanque (generando el movimiento de la masa del fluido mediante una pala) y la interacción de estas con un modelo de aprovechamiento de energía olamotriz, el de Columna Oscilante de Agua (OWC, Oscillating Water Column). Para ello se analizará la masa de agua dentro de la cámara así como el efecto de la presión de aire. Se experimentará en el laboratorio para calibrar y validar el modelo, además de llevar a cabo un análisis computacional donde se convergerán los resultados a los experimentales.

* SIMULACIÓN

Para comenzar con el cálculo computacional de los casos se usará un portátil con procesador Intel "Core i7-4510U", RAM de 8GB, disco duro de 1TB y tarjeta gráfica integrada Geforce 820M de 2GB de memoria.    

Dado que el sistema operativo integrado es un Windows 8.1, de entre las alternativas halladas para instalar el software OpenFOAM se opta por instalar una máquina virtual:
[[http://www.osboxes.org/]]

De entre los sistemas operativos de Linux, visto que Lubuntu es compatible con dicho programa, se elige la versión 14.04.

De entre las diferentes versiones del OpenFOAM, como posteriormente se quiere utilizar el IHFOAM (software actual y ampliamente utilizado, desarrollado a partir del OpenFOAM por la Universidad de Cantabria, enfocado a la generación de olas y absorción del retroceso del agua), por recomedación del desarrollador principal se lleva a cabo la instalación del OpenFOAM 2.2.2 siguiendo los pasos del siguiente enlace:
* [[Instalación de OpenFOAM en Ubuntu (14.04)|https://openfoamwiki.net/index.php/Installation/Linux/OpenFOAM-2.2.2/Ubuntu]]

Descargando el archivo desde el respositorio de GitHub:
* [[OpenFOAM en GitHub|https://github.com/OpenFOAM/OpenFOAM-2.2.x]]

En caso de querer descargar y compilar la última versión de OpenFOAM:
* [[http://www.openfoam.org/download/git.php]]


Artículos relacionados:
* [[ihfoam.ihcantabria.com|http://ihfoam.ihcantabria.com/]]: "What makes IHFOAM 2.0 different from the rest of solvers is a wide collection of boundary conditions which handle wave generation and active absorption at the boundaries."
  * [[Guide|http://openfoamwiki.net/index.php/Contrib/IHFOAM]]
  * Coastal Engineering  Volume 83, January 2014, Pages 259–270: [[Three-dimensional interaction of waves and porous coastal structures using OpenFOAM®. Part II: Application|http://www.sciencedirect.com/science/article/pii/S0378383913001464]]
  * Ocean Engineering  Volume 88, 15 September 2014, Pages 91–109: [[Numerical investigation of wave–structure interaction using OpenFOAM|http://www.sciencedirect.com/science/article/pii/S0029801814002169]]
  * [[IH2VOF|http://ih2vof.ihcantabria.com/]], la [[GUI|http://ih2vof.ihcantabria.com/gui]] está hecha en MATLAB. ¿Sólo la GUI, o IH2VOF es una implementación independiente de OHFOAM?
  * [[Pablo Higuera|http://www.ihcantabria.com/es/personal-ih/item/586-pablo-higuera]], [[phicau|https://github.com/phicau]], mantenedor del repositorio [[IHFOAM en GitHub|https://github.com/phicau/IHFOAM]]
  * [[https://www.linkedin.com/groups/IHFOAM-4548979?home=&gid=4548979]]
  * [[Grupo en LinkedIn de antiguos alumnos del IHCantabria|https://www.linkedin.com/groups/Antiguos-Alumnos-IHCantabria-4506706?trk=myg_ugrp_ovr]]
  * [[Máster Universitario en Gestión Integrada de Zonas Costeras|http://www.unican.es/WebUC/catalogo/planes/detalle_od.asp?id=44&cad=2014]] 
  * Ocean Engineering  Volume 76, 15 January 2014, Pages 65–74: [[Time-domain modeling of a fixed detached oscillating water column towards a floating multi-chamber device|http://www.sciencedirect.com/science/article/pii/S0029801813004253#]]
* [[http://www.totalsim.us]]
* [[Ensayo casero OWC + turbina Wells-Universidad de Wisconsin Madison|http://owcwaveenergy.weebly.com/our-demonstrations.html]]
# Frameworks para Python
## Django:
Django es lo que se conoce como un framework “full stack” para Python con el cual se pueden abordar todo tipo de proyectos en este lenguaje como el desarrollo web escalable y de alta calidad.
Se trata del entorno de desarrollo de Python más popular, ya que permite un desarrollo ágil al encargarse de manejar los controladores.

Ventajas | Desventajas
-- | --
Cuenta con un sistema de autentificación de usuarios. | complejo cuando se trabaja con sockets.
Manejo de versiones que permite una distribución simple de actualizaciones. | difícil a la hora de realizar API Rest
Dispone de una inmensa comunidad de usuarios en internet. | Extensa documentación, que a veces puede llegar a ser confusa y dispersa.

### ORM:Django 
### Instalación: Su instalacion es simple en el símbolo del sistema con el siguiente comando: **pip install django**
Una vez completada la instalación, puede verificar su instalación de Django ejecutando django-admin --version en el símbolo del sistema.
### Documentación 
* [web-django](https://docs.djangoproject.com/en/4.0/topics/install/#installing-official-release) 
* [ventajas y desventajas django](https://www.ilimit.com/blog/flask-vs-django/)

<h2>Framework : Laravel</h2>
<p>Laravel es uno de los frameworks más utilizados y de mayor comunidad 
en el mundo de Internet. Laravel pone énfasis en la calidad del código, 
la facilidad de mantenimiento y escalabilidad, lo que permite realizar 
proyectos desde pequeños a grandes o muy grandes.</p>


Ventajas | Desventajas
-- | --
Cuenta con un sistema de migraciones | La instalación se hace mediante Composer
Utiliza un sistema ORM muy potente | Está pensado para las últimas versiones de PHP
Comunidad extremadamente activa | La curva de aprendizaje es más lenta


<h4>
<a id="user-content-orm-utilizado--eloquent" class="anchor" href="https://github.com/PlataformasWeb-P-AA2022/taller09-BryanRODriguez22/wiki/Framework-de-Desarrollo-de-lenguajes-de-programaci%C3%B3n---PHP#orm-utilizado--eloquent" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h4><h4>ORM utilizado : Eloquent</h4>
<p>Eloquent es el ORM de laravel que implementa el patrón de 
arquitectura Active Record. Eso significa que cada tabla en la base de 
datos corresponde a una clase PHP (modelo) que interactúa con ella.</p>
<h3>
<a id="user-content-instalación-de-laravel-en-windows" class="anchor" href="https://github.com/PlataformasWeb-P-AA2022/taller09-BryanRODriguez22/wiki/Framework-de-Desarrollo-de-lenguajes-de-programaci%C3%B3n---PHP#instalaci%C3%B3n-de-laravel-en-windows" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Instalación de Laravel en Windows</h3>
<ol>
<li>
<p>Instalar el xampp.exe obtenido de la <a href="https://www.apachefriends.org/index.html" rel="nofollow">Pagina Oficial - XAMPP</a></p>
</li>
<li>
<p>Instalar composer.exe que se puede descargar desde la <a href="https://getcomposer.org/download/" rel="nofollow">Pagina oficial - Composer</a>.</p>
</li>
<li>
<p>Al finalizar la instalación de composer, iniciamos un CMD donde verificaremos la versión de php y el composer.</p>
<p><code>php -v </code></p>
<p><code>composer -version </code></p>
</li>
<li>
<p>Un vez ubicados en la ruta correspondiente, crearemos un proyecto de Lavarel con el siguiente comando.</p>
<p><code>composer create-project laravel/laravel nombre_del_proyecto --prefer-dist</code></p>
</li>
</ol>
<h3>
<a id="user-content-documentación-oficial" class="anchor" href="https://github.com/PlataformasWeb-P-AA2022/taller09-BryanRODriguez22/wiki/Framework-de-Desarrollo-de-lenguajes-de-programaci%C3%B3n---PHP#documentaci%C3%B3n-oficial" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Documentación Oficial</h3>
<p><a href="https://github.com/PlataformasWeb-P-AA2022/taller09-BryanRODriguez22/wiki/www.apachefriends.org/index.html">XAMPP </a>
<a href="https://getcomposer.org/download/" rel="nofollow">Composer </a>
<a href="https://laravel.com/docs/9.x" rel="nofollow">Laravel </a></p>Framework : Laravel

Laravel es uno de los frameworks más utilizados y de mayor comunidad en el mundo de Internet. Laravel pone énfasis en la calidad del código, la facilidad de mantenimiento y escalabilidad, lo que permite realizar proyectos desde pequeños a grandes o muy grandes.
Ventajas 	Desventajas
Cuenta con un sistema de migraciones 	La instalación se hace mediante Composer
Utiliza un sistema ORM muy potente 	Está pensado para las últimas versiones de PHP
Comunidad extremadamente activa 	La curva de aprendizaje es más lenta
ORM utilizado : Eloquent

Eloquent es el ORM de laravel que implementa el patrón de arquitectura Active Record. Eso significa que cada tabla en la base de datos corresponde a una clase PHP (modelo) que interactúa con ella.
Instalación de Laravel en Windows

    Instalar el xampp.exe obtenido de la [Pagina Oficial - XAMPP](https://www.apachefriends.org/index.html)

    Instalar composer.exe que se puede descargar desde la [Pagina oficial - Composer](https://getcomposer.org/download/).

    Al finalizar la instalación de composer, iniciamos un CMD donde verificaremos la versión de php y el composer.

    php -v

    composer -version

    Un vez ubicados en la ruta correspondiente, crearemos un proyecto de Lavarel con el siguiente comando.

    composer create-project laravel/laravel nombre_del_proyecto --prefer-dist

Documentación Oficial

[XAMPP ](https://github.com/PlataformasWeb-P-AA2022/taller09-BryanRODriguez22/wiki/www.apachefriends.org/index.html)[Composer ](https://getcomposer.org/download/)Laravel
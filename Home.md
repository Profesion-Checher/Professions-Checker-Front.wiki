Bienvenidos a la wiki de Professions-Checker!



Universidad EAFIT
Departamento de Informática y Sistemas
Proyecto integrador 2
	























Proyecto 
Professions Checker







Versión 1.0




**Tabla de Contenidos**

**Sección 1. Generalidades del proyecto**

**1.1	Descripción del problema y su solución (software)**

**1.2	Personas y roles del proyecto**

**1.4	Descripción del proceso de interacción**

**1.5 Glosario de Términos**

**Sección 2. Determinación de necesidades**

**Sección 3: User Story Mapping y backlog de producto**

**3.1 Story mapping**

**3.2 Backlog de producto**

**Sección 4: Sprint Backlog**

**Sección 5: Prototipos iniciales**



**TABLAS DE CONTENIDO PARA ANEXOS Y ELEMENTOS GRÁFICOS**

**Anexo 1. Story mapping**

**Anexo 2. Backlog**

**Anexo 3. Mockup página de inicio.**

**Anexo 4. Mockup página de inicio de sesión.**

**Anexo 5. Mockup página de ver salarios.**

 
**Sección 1. Generalidades del proyecto**

1.1	Descripción del problema y su solución (software)
Se requiere una herramienta para analizar la oferta y la demanda de las distintas carreras y especializaciones dentro de las profesiones afines con la tecnología. Actualmente, los estudiantes y profesionales enfrentan dificultades para identificar qué campos dentro del desarrollo tecnológico tienen mayor demanda en el mercado, cuáles ofrecen mejores salarios y qué tendencias emergentes están moldeando la industria.
Para abordar este problema, se propone el desarrollo de un programa basado en inteligencia artificial (IA) que recopile y analice información de diversas fuentes, como bases de datos y sitios web. Esta herramienta permitirá generar un análisis preciso del estado actual del mercado laboral, brindando a los usuarios datos relevantes sobre las especializaciones más solicitadas, mejor remuneradas y en crecimiento.

1.2	Personas y roles del proyecto

Persona	Contacto	Rol
José Miguel Burgos Cuartas	301241 89 81 / jmburgoc@eafit.edu.co	Scrum Master

Miguel Ángel Díaz Valencia	3044939765 / madiazv1@eafit.edu.co  	Arquitecto

Marcela Londoño León	3041065984 / mlondonol@eafit.edu.co 	Tester

Jerónimo Velasquez Escobar	3122970274 / jvelasquee@eafit.edu.co 	Desarrollador

Mateo Rios 		Cliente/ Product Owner 


1.3 Público objetivo y contexto

El sistema está diseñado para ser utilizado por diferentes grupos de usuarios, cada uno con necesidades y objetivos específicos.
●	Estudiantes de carreras afines a la tecnología.
○	Consultan información sobre las carreras más demandadas por los aspirantes universitarios.
○	Analizan tendencias sobre las especializaciones y carreras más demandadas y mejor remuneradas.
○	Usan el sistema para orientar sus decisiones académicas y profesionales.

●	Profesionales en tecnología y recién graduados.
○	Buscan información para redirigir su carrera hacia áreas con mayor demanda.
○	Comparan salarios y oportunidades de crecimiento en diferentes especialidades.
○	Identifican nuevas tendencias y tecnologías emergentes.

●	Empresas y reclutadores
○	Acceden a estadísticas sobre la disponibilidad de profesionales en distintas carreras..
○	Evalúan qué áreas tienen mayor escasez de talento para ajustar estrategias de contratación.
○	Comparar las tendencias salariales y el crecimiento de la demanda en distintas tecnologías.

1.4	Descripción del proceso de interacción 

Proceso de interacción para un usuario (No administrador)

1.	Ingreso a la página
○	El usuario accede a la plataforma y explora las opciones disponibles.

2.	Exploración de carreras
○	Si el usuario es un estudiante indeciso, puede seleccionar la opción "No sé qué estudiar".
○	Basándose en datos recopilados, el sistema le mostrará una lista de programas académicos recomendados.
○	Si le interesa alguna opción, podrá consultar en qué universidades está disponible y, si lo desea, iniciar el proceso de aplicación.

3.	Búsqueda de maestrías o especializaciones
○	Si el usuario está interesado en continuar su formación con una maestría o especialización, puede acceder a las secciones "Maestrías" o "Especialidades".
○	El sistema le mostrará una lista con las mejores opciones disponibles.
○	Podrá explorar las universidades que ofrecen estos programas y, si lo desea, comenzar el proceso de postulación.

4.	Proceso de un administrador
○	El administrador podrá observar los datos recopilados de la aplicación, podrá ver gráficas de los resultados obtenidos con el fin de plantear distintas estrategias para la organización.

1.5 Glosario de Términos

Inteligencia Artificial: Es el conjunto de algoritmos planteados con la misión de crear máquinas que presenten las mismas capacidades que el ser 
humano.

Oferta: Es la cantidad de personas que ofrecen su trabajo en el mercado.

Demanda: Es la cantidad de trabajadores que las empresas buscan contratar.

Tecnología: Es el conjunto de conocimientos y técnicas que se aplican con el propósito de alcanzar un objetivo o solucionar un problema.

Tendencia: Es la inclinación en las personas y en las cosas hacia determinados fines.

Mercado laboral: Es donde se converge la oferta y la demanda laboral.

Salario: Es la retribución económica que recibe un trabajador por la prestación de sus servicios.

Industria: Es el conjunto de actividades económicas que tienen el propósito de producir, transformar y distribuir bienes y servicios.

**Sección 2. Determinación de necesidades**

Sesión	SESIÓN # 1, FECHA: 7/02/25

Descripción técnica usada:	Búsqueda de casos de uso, Lluvia de ideas

Registro (Evidencia):	 
![image](https://github.com/user-attachments/assets/5a595f40-1f42-47d9-982b-22f9b31427f1)


Conflictos Presentados:	Falta de enfoque en la problemática a realizar

Tema tratado en la sesión:	Buscamos el enfoque objetivo de el proyecto, y buscamos herramientas que nos ayuden en el desarrollo del mismo

Implicados en la sesión:	 Mateo Rios, Jose Miguel Burgos Cuartas, Miguel Angel Diaz Valencia, Marcela Londoño Leon y Jeronimo Velasquez Escobar

2.2 Exploración de antecedentes y aplicaciones similares 

En la búsqueda de información de aplicaciones o páginas web relacionadas con nuestro proyecto, logramos identificar que la mayoría de estas son blogs que relatan las diferentes opciones que los futuros estudiantes tienen, infiriendo nos damos cuenta que estas aplicaciones se basan en recopilar datos y en base a estos, dar recomendaciones de los mismos.

Por otro lado también encontramos que hay distintas páginas web que se basan en formularios donde el usuario ingresa/contesta distintas preguntas o datos, estos son recopilados por la aplicación y en base a los mismos muestra las distintas rutas de aprendizaje que el usuario podrá tomar, la mayoría de estas páginas están centradas en la elección de carreras universitarias.

Por último encontramos que hay aplicaciones que se enfocan en encontrar la universidad del usuario basado en la elección de una carrera universitaria.

Dicho esto seleccionamos 3 aplicaciones o páginas web que trabajan de la manera anteriormente explicada.
BLOG

-	https://universidadesyprofesiones.com/actualidad/las-10-carreras-con-mayor-demanda-en-el-mercado-laboral
 
![image](https://github.com/user-attachments/assets/67dc8c76-5258-429c-84a0-f1ad213e40c3)


ENCUESTA

-	https://logrosperu.com/test-vocacional

![image](https://github.com/user-attachments/assets/35f83c0c-42f6-459e-b2ba-f6b19e875533)

 
BÚSQUEDA DE UNIVERSIDAD

-	https://www.emagister.com/blog/titulaciones/bachillerato/estudiar-despues-bachillerato/
 
![image](https://github.com/user-attachments/assets/55fc0e76-3d2b-4f75-aaec-c6c254a6e3ad)



**Sección 3: User Story Mapping y backlog de producto**

3.1 Story mapping

![image](https://github.com/user-attachments/assets/187a7580-8e0c-4a95-b6da-bd323c92dbe9)

 
Anexo 1. Story mapping

https://miro.com/welcomeonboard/QXFkNEVUS3hRc3M0Y2F5aDEvTDZmMCtnU09LajhZQnI4N1k3SVRsN3dGb0JCL01ybkVoaldNc2h1a3VxUDQzNGtEV2k1Tk1mYkFsMk9wa1h5aDBIdDg4d2h0MVhuODJGNmpFYmljMVBQajRraU1waVJtOUlmNVpHNzl1bkQrakl0R2lncW1vRmFBVnlLcVJzTmdFdlNRPT0hdjE=?share_link_id=665303902898

3.2 Backlog de producto

![image](https://github.com/user-attachments/assets/3c940cee-b236-4f1b-acd5-dc251d03c4a8)
 

Anexo 2. Backlog

https://github.com/orgs/Profesion-Checher/projects/1/views/1
**Sección 4: Sprint Backlog**
Para el sprint 1 se tiene descripción y criterio de aceptación en las historias de usuario, además se asignaron la persona que se va a encargar de hacerla, al ingresar al link se puede ver a detalle.
https://github.com/orgs/Profesion-Checher/projects/1/views/1



**Sección 5: Prototipos/ mockups**

![image](https://github.com/user-attachments/assets/e1981554-bee4-4687-9b99-c0794104b10d)

 
Anexo 3. Mockup página de inicio.

![image](https://github.com/user-attachments/assets/c5d1aaba-ce91-4b9a-9723-f0dc1b11602a)

 
Anexo 4. Mockup página de inicio de sesión.

![image](https://github.com/user-attachments/assets/e4527d8c-d0b9-40d4-a640-245e8110cff8)

 
Anexo 5. Mockup página de ver salarios.


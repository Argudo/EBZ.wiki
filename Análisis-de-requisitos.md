# Documentación EBZ
## 1. Plan de proyecto
### 1.1. Recursos humanos
- Scrum Master : José Luis Argudo Garrido
- Product Owner : Manuel Pérez Ruiz
- Arquitecto software: Pedro José García Romera
- Analista: Juan Manuel Grondona Nuño
- Diseñador de interfaz de usuario: José Luis Argudo Garrido, Manuel Pérez Ruiz
- Programador : Pedro Jose García Romera, José Luis Argudo Garrido, Manuel Pérez Ruiz, Juan Manuel Grondona Nuño
- Tester : Pedro Jose García Romera, José Luis Argudo Garrido, Manuel Pérez Ruiz, Juan Manuel Grondona Nuño
- Administrador de sistemas: Juan Manuel Grondona Nuño
### 1.2. Periodicidad de las reuniones
Las reuniones se celebrarán cada semana y presencialmente. También se celebrarán reuniones telemáticas vía Discord para problemas puntuales.
### 1.3. Reglas
- Para la declaración de variables usaremos la notación húngara, para mayor legibilidad del código y facilidad al uso. Esta regla no se aplicará para las declaraciones de variables para las entidades, ya que estás se compartirán con la base de datos.
#### 1.3.1. Definición 'DONE'
Para dar el DONE a una historia deberá estar implementada, pasar pruebas básicas y estar sincronizada con la rama principal
### 1.4. Herramientas utilizadas
- IntelliJ
- Eclipse
- Discord
- Draw.io
- Xampp (phpmyadmin)
- GitHub
### 1.5 Modelo de casos de uso
![Casos de uso](https://github.com/Argudo/EBZ/blob/main/An%C3%A1lisis/Caso_de_uso.png)
### 1.6 Modelo UML
![UML](https://github.com/Argudo/EBZ/blob/main/An%C3%A1lisis/UML%20-%20vertical.png)
### 1.7 Bocetos
#### 1.7.1 Pág. Inicio
![Boceto pág. Inicio](https://github.com/Argudo/EBZ/blob/main/An%C3%A1lisis/Bocetos/Pagina%20Inicio.jpg)
#### 1.7.2 Pág. Iniciar Sesión
![Boceto pág. Iniciar Sesión](https://github.com/Argudo/EBZ/blob/main/An%C3%A1lisis/Bocetos/Pagina%20Iniciar%20Sesion.jpg)
#### 1.7.3 Pág. Cuenta
![Boceto pág. Cuenta](https://github.com/Argudo/EBZ/blob/main/An%C3%A1lisis/Bocetos/Pagina%20Cuenta.png)
## Generación de Tarjetas
### Bin Tarjeta
Los seis primeros números de la tarjeta conforman el bin de la tarjeta esto representa según el dígito lo siguiente:
- 1er dígito, Indica el Identificador de la gran industria (MII)
- 2º-6º dígito, Indica el Número de Identificación del Emisor (IIN)
- 7º-15º dígito, Indica el Número de Cuenta
- Ult. dígito, Indica el Dígito de Control
### Plantilla
Teniendo en cuenta lo anterior, estableceremos las siguiente plantilla para la generación de los números de tarjeta  
  
**[4161 80TR CCCC CCCX]**
- T: Tipo de tarjeta: Débito[0], Crédito[1], Prepago[2]
- R: Rango tarjeta: Nulo[0], Gold[0], Platinum[1], Diamond[2], Black[3]
- C: Derivado del número de cuenta  
- X: El dígito de control  
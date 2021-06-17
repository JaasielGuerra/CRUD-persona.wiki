# Organización de paquetes

Para organizar los paquetes se usa el patrón MVC, independientemente se crean otros paquetes como para utilidades, recursos, etc, pero los principales son: controller, view y model.

![paquetes](https://github.com/JaasielGuerra/CRUD-persona/blob/master/img/paquetes.png)

# Conectar View y controller

**Para conectar ambas capas de la aplicación se hace lo siguiente:**

Primero, los componentes que se desea controlar, deben ser públicos, los que aparecen señalados están con el modificador `public`

![publicos](https://github.com/JaasielGuerra/CRUD-persona/blob/master/img/componentes-publicos.png)

Para nombras los componentes, es recomendable usar prefijos, para identificar a los componentes más fácil. Se puede encontrar informacion de la nomenclatura para los prefijos aqui: https://losteletubbies2019.blogspot.com/p/awt-en-java.html

![prefijos](https://github.com/JaasielGuerra/CRUD-persona/blob/master/img/prefijos.png)

En la vista no debe haber nada mas que código de vista

![codigo-vista](https://github.com/JaasielGuerra/CRUD-persona/blob/master/img/codigo-vista.png)

El controlador, debe recibir a la vista en su parámetro.
[Ir a controller](https://github.com/JaasielGuerra/CRUD-persona/blob/master/AppSoporte/src/main/java/com/apioriente/appsoporte/controller/CrudPersonaController.java)

``` java
    /**
     * El constructor recibe la vista como parametro para tomar el control de
     * ella
     *
     * @param frmCrudPersona
     */
    public CrudPersonaController(FrmCrudPersona frmCrudPersona) {
        this.frmCrudPersona = frmCrudPersona;
        init();
    }
```
 Es una buena práctica inicializar cosas en un metodo fuera del constructor, por ejemplo un método llamado `init()`

```java
   /**
     * Programar los eventos aqui, u otras rutinas de inicializacion, como por
     * ejemplo consultas a base de datos, reinicio de formularios, etc...
     *
     * NOTA: Recordar que este metodo solo se llama una sola vez cuando esta
     * clase es instanciada
     */
    private void init() {
        frmCrudPersona.btnGuardar.addActionListener((ae) -> {
            registrarPersona();
        });
        frmCrudPersona.btnActualizar.addActionListener((ae) -> {
            actualizarPersona();
        });
        frmCrudPersona.btnEditar.addActionListener((ae) -> {
            editarPersona();
        });
        frmCrudPersona.btnEliminar.addActionListener((ae) -> {
            eliminarPersona();
        });
        frmCrudPersona.btnConsultar.addActionListener((ae) -> {
            consultarPersonas();
        });

        personaDAO = DAOManager.getInstancia().getPersonaDAO();

        resetFormulario();
        consultarPersonas();

        frmCrudPersona.setVisible(true);
    }

```
Ahora para conectar ambos objetos se hace le siguiente forma, primero se crea la instancia de la vista, luego la del controlador, y se pasa la vista en su parámetro.
[Ir al código](https://github.com/JaasielGuerra/CRUD-persona/blob/master/AppSoporte/src/main/java/com/apioriente/appsoporte/Main.java)

```java
    FrmCrudPersona frmCrudPersona = new FrmCrudPersona();
    CrudPersonaController crudPersonaController = new CrudPersonaController(frmCrudPersona);
```

Es buena práctica realizar la instancia de la aplicación dentro del método que java swing proporciona, para que se ejecute dentro del hilo correspondiente

```java
  /**
   * Es una buena practica hacer la instancia de la aplicacion dentro del
   * hilo que swing proporciona
   */
   SwingUtilities.invokeLater(() -> {

     FrmCrudPersona frmCrudPersona = new FrmCrudPersona();
     CrudPersonaController crudPersonaController = new CrudPersonaController(frmCrudPersona);

   });
```

# Uso patrón DAO

## Paquete com.apioriente.appsoporte.model

Dentro del paquete `model` se encuentran las siguientes clases

![modelo](https://github.com/JaasielGuerra/CRUD-persona/blob/master/img/modelo.png)

**DAOManager:** es una clase que implementa el [singleton](https://refactoring.guru/es/design-patterns/singleton), en ella se deben instanciar cada uno de los DAO que se vayan creando, de este modo tener una única instancia de ellos en toda la aplicación.

**EMFactory:** es otra de las clases que implementan [singleton](https://refactoring.guru/es/design-patterns/singleton), esta clase es para mantener una única instancia de `EntityManagerFactory`.

**Parameter:** es un modelo para enviar parámetros de consulta a los DAO.

## Paquete com.apioriente.appsoporte.model.dao.servicio

Dentro del paquete servicios se encuntran las siguientes clases e interfaces

![servicios](https://github.com/JaasielGuerra/CRUD-persona/blob/master/img/servicios.png)

**CRUD:** interfaz que contiene los metodos comunes para un CRUD

**CRUDImpl:** Implementación metodos CRUD

**DAO:** Interfaz de los método comunes para consultar

**DAOImplm:** Implementa los metodos contenidos en **DAO** para realizar consultas

## Implementando un DAO

Antes de continuar, de antemano ya se deberia tener mapeada la entidad para el cual vamos a crear el DAO.

Para implementar el patrón DAO, se debe extender de la siguiente clase como se ve a continuación. Se indica el tipo de entidad, el tipo de llave primaria para esa entidad, y se llama al constructor padre con la instrucción `super`. [Ir al código](https://github.com/JaasielGuerra/CRUD-persona/blob/master/AppSoporte/src/main/java/com/apioriente/appsoporte/model/dao/PersonaDAO.java)
```java
/**
 *
 * @author jaasi
 */
public class PersonaDAO extends DAOImpl<Persona, Integer> implements Serializable {

    public PersonaDAO(EntityManagerFactory emf) {

        super(Persona.class, emf.createEntityManager());

    }

}
```

## Registrar el DAO
[Ir al código](https://github.com/JaasielGuerra/CRUD-persona/blob/master/AppSoporte/src/main/java/com/apioriente/appsoporte/model/DAOManager.java)

Primero se crea el objeto
```java
    private final PersonaDAO personaDAO;
```

Se crea la instancia dentro del constructor de la clase, que cabe destacar que su modificador de alcance es `private`
```java
    personaDAO = new PersonaDAO(emf);
```

Por último se crea su metodo  `get`, ojo, solo `get`
```java
   public PersonaDAO getPersonaDAO() {
        return personaDAO;
    }
```

## Usar el DAO

Para usar un DAO primero se obtiene su instancia así

```java
   private PersonaDAO personaDAO; //objeto DAO

   personaDAO = DAOManager.getInstancia().getPersonaDAO(); //obtener instancia
```

Generalmente la instancia se hace dentro del método `init()` antes descrito al inicio de la documentación.

### Crear una entidad

Para crear una entidad en la base de datos se llama al método `create()`

```java
        try {

            personaDAO.create(entity);

        } catch (Exception ex) {
            
        }
```

### Actualizar entidad

Para eso se llama al metodo `update()`

```java

        try {
           
            personaDAO.update(entity);

        } catch (Exception ex) {
           
        }
      
```

### Realizar consultas

[Documentación de JPQL](https://wiki.eclipse.org/EclipseLink/UserGuide/JPA/Basic_JPA_Development/Querying/JPQL)

[Expresiones JPQL](https://www.eclipse.org/eclipselink/documentation/2.7/jpa/extensions/jpql.htm#BABCIECD)

En este ejemplo, se están consultando todos los registros que estén con estado = 1.

Primero se crea una lista de parámetros que deseamos enviar a la consulta.

```java
 List<Parameter> p = new ArrayList<>();
 p.add(new Parameter("estado", 1));
```

Se ejecuta la consulta y se obtienen los datos.

```java
 List<Persona> personas = personaDAO.readByQuery("SELECT p FROM Persona p WHERE p.estado = :estado", p);
```
Se observa como el parámetro declararado como `estado` concuerda con el parámetro que se indica en la consulta `:estado`
# Uso utilidades

## Validar JTextField

Se hace uso de la utilidad `ValidarJTextField`.

```java
        boolean camposVacios = ValidarJTextField.camposVacios(frmCrudPersona.txtNombre, frmCrudPersona.txtApellido);
        if (camposVacios) {
            MsjValidacion.msjJTextFieldRequeridos(frmCrudPersona);
            return; //retornar para no continuar con la ejecucion del metodo
        }
```

Y en caso de que la validación falle, se verá asi.

![validacion](https://github.com/JaasielGuerra/CRUD-persona/blob/master/img/validacion.png)

## Llenar tabla con datos

Se hace uso de la utilidad `TablaUtil`.

Se debe respetar que el orden en que estan los campos en la tabla, asi es como deben colocarse los campos deseados en el arreglo String[], y tambien el nombre de los campos no debe ser como estan el la tabla de la base de datos, sino como fueron mapeados en Java. [Ver entidad Persona](https://github.com/JaasielGuerra/CRUD-persona/blob/master/AppSoporte/src/main/java/com/apioriente/appsoporte/model/entidades/Persona.java)

```java
        String[] campos = {"idPersona", "nombre", "apellido"}; //se crea el arreglo de los campos deseados para mostrar en la tabla
        TablaUtil.llenarTablaConEntity(frmCrudPersona.tblPersonas, personas, campos, 0);
```
Solo con hacer uso de este metodo de la utilidad, se va llenar la tabla con los datos y campos indicados, no hay que hacer nada más...

# Uso componente JGImageChoose

La documentación respectiva para incluir el componente en Netbeans y la información de cada método publico están [aquí](https://github.com/JaasielGuerra/JGImageChoose)

## Usar el componente

El primer paso sería darle una imagen por defecto desde el inicio.

```java
       /**
         * Es importante darle una imagen por defecto al componente desde el
         * inicio
         */
        frmCrudPersona.fotoPersona.setImagePath("ruta_hacia_imagen");
```

Ahora para obtener y guardar la imagen en disco se hace de la siguiente manera. Para la realización de esta tarea se apoya de la API JavaNIO, su documentación está [aquí](https://www.tutorialspoint.com/java_nio/java_nio_file.htm), esta forma parte de las librerías estándar de Java, no hay que incluir dependencias.

```java
        //nombre de la imagen a guardar
        String imagen = obtenerNombreImagen(frmCrudPersona.fotoPersona.getImagePath());

        //el componente JGImageChoose devuelve la ruta donde esta la imagen
        Path origen = Paths.get(frmCrudPersona.fotoPersona.getImagePath());

        //el destino es donde se desea guardar la imagen en disco
        //en este caso se guarda en el directorio del usuario
        Path destino = Paths.get("ruta_deseada" + File.separator + imagen);

        try {
            Files.copy(origen, destino, StandardCopyOption.REPLACE_EXISTING);
        } catch (IOException ex) {
            
        }
```

Entiendase que el metodo `obtenerNombreImagen()` es el siguiente.

No tiene mucha importancia explicar como hace su objetivo, mas sí, es importante explicar que hace, y justamente es obtener el nombre del archivo seleccionado dada una ruta absoluta. Ejemplo `"ruta/hacia/imagen.png"` el método toma esa ruta y devuelve lo siguiente `"imagen.png"`.

```java
    /**
     * Obtener el nombre de la imagen que se carga
     *
     * @param ruta
     * @return
     */
    private String obtenerNombreImagen(String ruta) {
        String[] split = ruta.split(File.separator);
        return split[split.length - 1];
    }
```



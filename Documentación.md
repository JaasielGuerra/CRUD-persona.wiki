# Organización de paquetes

Para organizar los paquetes se usa el patrón MVC, independientemente se crean otros paquetes como para utilidades, recursos, etc, pero los principales son: controller, view y model.

imagen paquetes

# Conectar View y controller

**Para conectar ambas capas de la aplicación se hace lo siguiente:**

Primer, los componentes que se desea controlar, deben ser publicos, los que aparecen señalados están con el modificador `public`

imagen componentes-publicos

Para nombras los componentes, es recomendable usar prefijos, para identificar a los componentes más fácil. Se puede encontrar informacion de la nomenclatura para los prefijos aqui: https://losteletubbies2019.blogspot.com/p/awt-en-java.html

imagen prefijos

En la vista no debe haber nada mas que código de vista

imagen codigo-vista


El controlador, debe recibir a la vista en su parámetro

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
Ahora para conectar ambos objetos se hace le siguiente forma, primero se crea la instancia de la vista, luego la del controlador, y se pasa la vista en su parámetro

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
# Uso utilidades
# Uso componente JGImageChoose

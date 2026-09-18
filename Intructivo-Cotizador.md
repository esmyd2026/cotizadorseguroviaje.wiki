# Proceso de cotización inicial

El proceso de cotización fue diseñado como una experiencia **progresiva, clara y dinámica**, evitando presentar al usuario todos los campos desde el inicio.

La información se solicita por etapas y el indicador superior permite conocer en todo momento el avance dentro del proceso:

**Tu viaje → Tus datos → Cotización → Confirmación → Pago**

---

## 1. Configuración del viaje

### ¿Cómo será tu recorrido?

El proceso comienza definiendo las características generales del viaje.

El usuario puede seleccionar entre:

- **Un destino:** viaje directo hacia un único país.
- **Varias paradas:** recorrido que incluye entre **2 y 5 países**.

Esta selección permite adaptar dinámicamente los siguientes pasos de la cotización, mostrando únicamente la información necesaria.

En esta primera etapa todavía no se solicitan datos personales, manteniendo el inicio del proceso **rápido y sencillo**.

<img width="1366" height="812" alt="cotizadorParametrosViaje001" src="https://github.com/user-attachments/assets/389ac732-588a-4328-846c-2fd5c1de0d71" />


---

## 2. Selección del destino

### Búsqueda dinámica de países

Una vez definido el tipo de recorrido, el usuario selecciona el país o los países que formarán parte de su viaje.

El selector permite:

- Buscar países por nombre.
- Visualizar los destinos disponibles.
- Seleccionar rápidamente un país.
- Agregar destinos cuando el viaje incluye varias paradas.

La información de los países es obtenida a través del **backend de Laravel**, que se encarga de comunicarse con el servicio externo de países y normalizar los datos antes de enviarlos a Vue.

La región asociada a cada destino será utilizada posteriormente para determinar el **recargo correspondiente en la cotización**.

<img width="1366" height="814" alt="cotizadorParametrosViaje002" src="https://github.com/user-attachments/assets/8201cde9-4040-457e-a3b2-05415284a146" />

---

## 3. Fechas del viaje

### ¿Cuándo viajas?

Después de seleccionar el destino, el usuario debe indicar:

- **Fecha de salida.**
- **Fecha de regreso.**

El sistema valida que las fechas sean coherentes y calcula automáticamente la duración total de la cobertura.

También se incluyen accesos rápidos para seleccionar duraciones frecuentes como:

- **1 semana.**
- **15 días.**
- **1 mes.**

Una vez seleccionadas las fechas, se muestra inmediatamente la duración calculada, por ejemplo:

> **Duración de la cobertura: 7 días de viaje**

El cálculo definitivo de los días utilizados para establecer el precio es realizado por el **backend**.


<img width="1366" height="812" alt="cotizadorParametrosViaje1" src="https://github.com/user-attachments/assets/54d42a9f-8d87-4980-a324-b363f2d7946a" />

---

# Datos del viajero

## 4. Registro de información personal

### ¿Quién va a viajar?

Una vez configurado el viaje, comienza la segunda etapa del proceso.

En esta pantalla se recopila la información necesaria para identificar al asegurado:

- **Nombres.**
- **Apellidos.**
- **Tipo de identificación.**
- **Número de identificación.**
- **Fecha de nacimiento.**
- **Correo electrónico.**
- **Teléfono.**

En la parte superior se mantiene visible un resumen del viaje seleccionado anteriormente, permitiendo al usuario conservar el contexto y editarlo si fue
ra necesario.

<img width="1366" height="1209" alt="quienviaja" src="https://github.com/user-attachments/assets/fdbac163-7748-4d8d-b837-6a1d0aa7cbb1" />

---

## 5. Validaciones de información

### Validaciones en tiempo real

Los datos ingresados son validados antes de permitir que el usuario continúe con la cotización.

El formulario proporciona retroalimentación directamente sobre los campos que presentan problemas.

Entre las validaciones implementadas se encuentran:

- Validación del **número de identificación**.
- Validación de la **fecha de nacimiento**.
- Validación del **correo electrónico**.
- Validación del **número telefónico según el país**.
- Verificación de **campos obligatorios**.

Cuando existe un error:

- El campo es resaltado visualmente.
- Se muestra una explicación debajo del campo.
- El usuario conserva la información ingresada.
- La acción **Ver mi cotización** permanece deshabilitada.

De esta manera se evita enviar información incorrecta al servidor y se proporciona una experiencia más clara al usuario.

<img width="1366" height="1236" alt="cotizadorParametrosViaje01" src="https://github.com/user-attachments/assets/31740c20-4533-4be4-a816-2ffe9f8da6a1" />

---

## 6. Información correctamente validada

Cuando todos los datos requeridos cumplen las validaciones, el sistema muestra visualmente que la información está completa.

El indicador de progreso refleja los campos completados y se habilita la acción:

**Ver mi cotización →**

El frontend proporciona la validación inmediata necesaria para mejorar la experiencia, pero el **backend vuelve a validar la información antes de generar la cotización**.

<img width="1366" height="1209" alt="cotizadorParametrosViaje2" src="https://github.com/user-attachments/assets/c963a039-df15-406d-bb7c-0c30e0065510" />


---

# Resultado de la cotización

## 7. Cotización generada

Una vez enviada la información, Laravel procesa los datos del viaje y genera la cotización.

La pantalla de resultado presenta de forma destacada:

- **Destino del viaje.**
- **Fechas de salida y regreso.**
- **Cantidad de días cubiertos.**
- **Valor total del seguro.**
- **Referencia de la cotización.**

El precio definitivo es calculado exclusivamente en el **backend**, evitando depender de valores calculados o modificados desde el navegador.

El usuario dispone de dos acciones principales:

- **Descargar PDF.**
- **Contratar seguro.**

<img width="1366" height="937" alt="cotizadorParametrosViaje3" src="https://github.com/user-attachments/assets/1a16b5ef-1126-42d0-a1ea-f0bd9d57a774" />

[cotizacion-SEG-2026-000088.pdf](https://github.com/user-attachments/files/32373614/cotizacion-SEG-2026-000088.pdf)

---


## 8. Desglose del precio

### ¿Cómo calculamos el precio?

Para mantener una interfaz limpia, el detalle del cálculo permanece inicialmente contraído.

El usuario puede desplegar la sección **¿Cómo calculamos el precio?** para consultar cómo se obtuvo el valor final.

El cálculo considera:

- **Cantidad de días del viaje.**
- **Tarifa diaria.**
- **Región del destino.**
- **Porcentaje de recargo aplicable.**
- **Monto correspondiente al recargo.**
- **Valor total de la cotización.**

La lógica comercial se encuentra centralizada en el **backend de Laravel** y no se replica dentro de los componentes Vue.

<img width="1366" height="1071" alt="desgloseprecio" src="https://github.com/user-attachments/assets/36911244-a068-4e4d-85db-506d52f74288" />

---

# Confirmación de contratación

## 9. Revisión de datos

### Confirma tus datos

Antes de iniciar el proceso de contratación, el sistema presenta un resumen de toda la información registrada.

El usuario puede revisar:

### Viajero

- **Nombre del asegurado.**
- **Número de identificación.**
- **Correo electrónico.**
- **Teléfono.**

### Viaje

- **Destino.**
- **Fecha de salida.**
- **Fecha de regreso.**
- **Cantidad de días.**

### Contratación

- **Valor total a contratar.**

Las secciones correspondientes pueden ser editadas antes de continuar.

<img width="1366" height="1033" alt="cotizadorParametrosViaje4" src="https://github.com/user-attachments/assets/21f98ecd-e211-4115-8479-6549947b3806" />


---

## 10. Confirmación de información

Para evitar contrataciones accidentales, el usuario debe confirmar expresamente que la información presentada es correcta.

Debe seleccionar:

> **Confirmo que los datos ingresados son correctos.**

Mientras esta opción no se encuentre seleccionada, el botón **Continuar al pago** permanece deshabilitado.

Una vez confirmados los datos, el sistema permite avanzar al siguiente paso.

<img width="1366" height="1033" alt="cotizadorParametrosViaje5" src="https://github.com/user-attachments/assets/dfff6df6-a4f1-43fc-9baf-d135465ac34d" />

---

# Proceso de pago

## 11. Simulación de pago

### Completa tu contratación

El proyecto incorpora una **simulación de pago** para representar el proceso completo de contratación sin realizar cargos reales.

La pantalla indica claramente que se encuentra en:

> **Modo demostración**

El usuario puede introducir los datos necesarios para simular la operación.

La interfaz incluye escenarios controlados para probar:

- **Pago aprobado.**
- **Pago rechazado.**

Esto permite comprobar el comportamiento de la aplicación ante diferentes respuestas de una operación de pago.

<img width="1366" height="1017" alt="cotizadorParametrosViaje6" src="https://github.com/user-attachments/assets/27f5b04b-5a6d-4345-a61c-f4ad7f5283e8" />

---

## 12. Confirmación del pago

Antes de ejecutar la simulación, el usuario debe aceptar expresamente la operación.

Mientras la confirmación no se encuentre seleccionada:

- El botón de pago permanece **deshabilitado**.
- No se procesa ninguna operación.

Después de aceptar las condiciones, se habilita el botón mostrando el importe exacto:

> **Pagar USD $24.15**

La interfaz también informa que los datos sensibles de la tarjeta, como el **número completo y CVV**, no son almacenados.

<img width="1366" height="1017" alt="cotizadorParametrosViaje7" src="https://github.com/user-attachments/assets/640c4337-249f-4991-b8be-ed88707fb5ab" />

---

# Contratación completada

## 13. Seguro contratado

Cuando la simulación de pago obtiene una respuesta satisfactoria, el proceso finaliza y la cotización cambia al estado **Contratado**.

La pantalla final muestra:

- **Confirmación de contratación.**
- **Referencia del seguro.**
- **Información de la operación.**
- **Acceso al comprobante.**

El usuario dispone de las siguientes acciones:

- **Descargar comprobante.**
- **Volver al inicio.**
- **Iniciar sesión.**

Con esta pantalla finaliza el flujo público iniciado con la selección del viaje.

<img width="1366" height="955" alt="cotizadorParametrosViaje8" src="https://github.com/user-attachments/assets/0011faa7-ae75-448b-bfb2-41f018b65bc7" />

---

# Acceso administrativo

## 14. Inicio de sesión

El sistema dispone de un área administrativa independiente del cotizador público.

Para acceder, el usuario autorizado debe proporcionar:

- **Correo o usuario.**
- **Contraseña.**

El acceso administrativo permite mantener separadas las operaciones internas de gestión del proceso utilizado por los clientes para realizar sus cotizaciones.

<img width="1366" height="599" alt="login" src="https://github.com/user-attachments/assets/e1922f1e-8e49-42ff-9136-4be2da21b183" />

---

# Panel administrativo

## 15. Cotizaciones y seguros

### Gestión comercial

El panel administrativo permite consultar las cotizaciones y contrataciones registradas dentro del sistema.

En la parte superior se presentan indicadores generales:

- **Total de cotizaciones.**
- **Total de contrataciones.**
- **Porcentaje de conversión.**
- **Ingresos correspondientes a seguros contratados.**

Para facilitar la consulta de información se incorporaron:

- **Buscador.**
- **Filtro por estado.**
- **Paginación.**

El listado principal presenta:

- **Referencia.**
- **Cliente.**
- **Identificación.**
- **Destino.**
- **Fecha de salida.**
- **Fecha de regreso.**
- **Valor total.**
- **Estado.**
- **Fecha de creación.**

Los registros pueden encontrarse principalmente en los estados **Cotizado** o **Contratado**.

<img width="1920" height="1411" alt="ADMIN_LISTADO_COTIZACION" src="https://github.com/user-attachments/assets/fde35db5-4360-426f-a383-b7912aab14d5" />

---

# Detalle de cotización y contratación

## 16. Consulta individual

Desde el panel administrativo es posible seleccionar **Ver detalle** para consultar toda la información relacionada con una cotización.

La información se organiza por secciones:

### Asegurado

- **Identificación.**
- **Correo electrónico.**
- **Teléfono.**

### Viaje

- **Tipo de recorrido.**
- **Destino o destinos.**
- **Fecha de salida.**
- **Fecha de regreso.**
- **Días cubiertos.**

### Precio

- **Tarifa diaria.**
- **Porcentaje de recargo.**
- **Subtotal.**
- **Monto del recargo.**
- **Total.**

### Pago

Cuando existe una contratación se presenta:

- **Referencia del pago.**
- **Estado.**
- **Monto.**
- **Código de autorización.**
- **Información no sensible de la tarjeta.**
- **Fecha del pago.**

### Cuenta del cliente

Cuando corresponde, también se muestra la información relacionada con la cuenta creada para que el asegurado pueda acceder posteriormente al sistema.

<img width="1920" height="1411" alt="PANEL_ADMIN_DETALLE_COTIZACION" src="https://github.com/user-attachments/assets/36decb11-4239-4b00-be3e-cfdc25cdad4d" />


# Resumen del flujo

El recorrido completo del sistema puede resumirse de la siguiente manera:

**1. Configurar viaje**  
↓  
**2. Seleccionar destino**  
↓  
**3. Seleccionar fechas**  
↓  
**4. Registrar datos del viajero**  
↓  
**5. Validar información**  
↓  
**6. Generar cotización**  
↓  
**7. Revisar y confirmar datos**  
↓  
**8. Simular pago**  
↓  
**9. Contratar seguro**  
↓  
**10. Consultar la operación desde el panel administrativo**

Este flujo permite mantener separadas las responsabilidades de cada etapa y proporciona al cliente una experiencia progresiva, evitando presentar toda la información requerida en una única pantalla.


# Retorno de envase (RTI)

Página para cruzar el **rutero de ventas (PDF)** con la **descarga RTI de SAP** y ver, cliente por cliente y referencia por referencia, qué envase se vendió y cuál volvió.

- Página: https://cpedrazapa-boop.github.io/rti-envase (GitHub Pages).
- Datos: se guardan en Firebase (Firestore, proyecto `rti-envase`). **En este repositorio solo está el código, no hay datos de clientes.**
- Acceso: se entra con una cuenta de Google. Solo pueden entrar los correos registrados en Firestore.

## Configuración (una sola vez)

### 1. Reglas de seguridad
Firebase → **Firestore Database → Reglas** → pegar el contenido de `firestore.rules` → **Publicar**.

### 2. Dar acceso a una persona
Firebase → **Firestore Database → Datos** → **Iniciar colección** `usuarios`:

| ID del documento | Campo | Tipo | Valor |
|---|---|---|---|
| el correo en minúsculas, ej. `nombre@empresa.com` | `rol` | string | `editor` o `lector` |

- **editor**: ve todo y carga archivos.
- **lector**: solo consulta y exporta.

Para quitar el acceso, se borra el documento de esa persona.

### 3. Dominio autorizado
Firebase → **Authentication → Configuración → Dominios autorizados** → agregar `cpedrazapa-boop.github.io`.

### 5. Usuario de solo consulta (sin correo)
Para que alguien entre solo a ver, con **usuario + clave de 4 dígitos**:
1. Firebase → **Authentication → Método de acceso** → activar **Correo electrónico/contraseña**.
2. Firebase → **Authentication → Usuarios → Agregar usuario**:
   - Correo: `USUARIO@rti-envase.app` (ej. `visualizacion@rti-envase.app`).
   - Contraseña: `rti-` seguido de los 4 dígitos (ej. para la clave 4821 → `rti-4821`).
3. Firestore → `usuarios` → documento con ID `USUARIO@rti-envase.app`, campo `rol` = `lector`.
4. En la página la persona solo escribe la clave de 4 dígitos: el usuario `visualizacion` va fijo.

Para cambiar la clave: Authentication → Usuarios → ⋮ → Restablecer contraseña (o borrar y crear de nuevo).

### 4. Primera carga
Entrar a la página como editor y arrastrar:
1. **Libro 1** (materiales de envase y maestro de clientes).
2. **Libro 2** (socios PMO).
3. La descarga **RTI** de SAP (.XLS) y el **rutero** del día (PDF).

Libro 1 y Libro 2 solo se vuelven a cargar cuando cambien.

## Uso diario
Arrastrar el RTI de SAP y el rutero del día. Si un documento de SAP se carga dos veces, se reemplaza, no se duplica. Un rutero de una fecha ya cargada también se reemplaza.

## Cálculos (igual que el Libro 3)
- **HL** = CC del envase / 100.000 (Libro 1). **Hectolitros** = Unidades × HL.
- **Movimiento**: 921 y 922 = Venta; 927 y 928 = Retorno.
- **Name Socio**: nombre del rutero más reciente; si no está, maestro del Libro 1; si no, Libro 2.
- **PMO ?**: comentario del Libro 2 o "No PMO".
- **Week** = SEMANA.NUM de Excel (la semana empieza el domingo).
- **Estatus por cliente** (referencia a referencia, en el rango de fechas elegido):
  - *Pendiente*: le falta devolver al menos una referencia (si vendió Marrón 330R debe volver Marrón 330R; un Flint 330R no lo compensa).
  - *Al día*: todas las referencias en cero.
  - *Sobre-retorno*: no debe nada y devolvió de más en alguna referencia.

## Archivos
- `index.html`: la página completa.
- `firestore.rules`: reglas de seguridad para pegar en Firebase.

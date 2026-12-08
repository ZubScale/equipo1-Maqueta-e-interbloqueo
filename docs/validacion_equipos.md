# Organización, pruebas y validación con los otros equipos

Jira: Historia **E1-73** (subtareas E1-74, E1-75, E1-76).

El Equipo 1 entrega la maqueta de la antecámara: puertas, interbloqueo, PIR y alarma. La identificación de usuarios es de otro equipo; mientras no se integra, se simula con `CLAVES_VALIDAS` en `config.py` y con los comandos `autorizar` / `rechazar` de la consola.

## 1. Responsables y contacto

| Equipo | Responsabilidad | Responsable | Contacto |
| :--- | :--- | :--- | :--- |
| Equipo 1 | Maqueta, puertas, interbloqueo, PIR, alarma | | |
| Identificación | Decidir si una persona está autorizada para una puerta | | |
| _(otro)_ | | | |

## 2. Interfaces entre equipos

### 2.1 Autorización (Identificación → Equipo 1)

El Equipo 1 solo necesita saber **qué puerta** y **si está autorizado**. No recibe ni guarda datos de la persona.

| Dato | Valores | En el código hoy |
| :--- | :--- | :--- |
| Puerta | `exterior` \| `interior` | `Antecamara.solicitar_apertura(nombre, autorizado)` |
| Autorizado | sí / no | Clave simulada (`solicitar_con_clave`) o comando de consola |

Por acordar con el equipo de identificación (subtarea E1-75):

- [ ] Medio de entrega (GPIO, serie, red, archivo…): ____________________
- [ ] Tiempo máximo de respuesta: ________ s
- [ ] Qué pasa si identificación no responde (se trata como rechazo): ☐ de acuerdo
- [ ] Fecha del acuerdo: ____________

### 2.2 Lo que el Equipo 1 garantiza a los demás

- Nunca están abiertas las dos puertas a la vez (interbloqueo).
- La puerta interior solo abre con alguien en la antecámara (PIR).
- Una autorización durante una alarma se ignora hasta el `reset`.
- Respuestas posibles a una solicitud: `ABIERTO`, `RECHAZADO`, `BLOQUEADO_INTERBLOQUEO`, `BLOQUEADO_SIN_PRESENCIA`, `BLOQUEADO_ALARMA`, `YA_ABIERTA`, `FALLA`.

## 3. Organización de la sesión conjunta

- **Fecha / hora:** ____________ **Lugar:** ____________
- **Asisten:** ______________________________________
- Antes de la sesión, cada equipo corre sus propias pruebas. El Equipo 1 corre:
  - [ ] `python3 -m unittest -v test_interbloqueo test_config` → 42 pruebas OK
  - [ ] `docs/plan_pruebas.md` secciones A y B en la maqueta
- Las fallas encontradas se registran en Jira (proyecto E1) con la etiqueta `cross-team`.

## 4. Checklist de pruebas conjuntas

| ID | Prueba | Equipos | Resultado esperado |
| :--- | :--- | :--- | :--- |
| V1 | Persona autorizada entra por la exterior | Identificación + E1 | Exterior abre; cierra tras el cruce en el PIR |
| V2 | Persona no autorizada en la exterior | Identificación + E1 | `RECHAZADO`; `error.wav` y LED rojo; la puerta no se mueve |
| V3 | Autorizada en la interior con alguien en la antecámara | Identificación + E1 | Interior abre |
| V4 | Autorizada en la interior con la antecámara vacía | Identificación + E1 | `BLOQUEADO_SIN_PRESENCIA` aunque esté autorizada |
| V5 | Autorización mientras la otra puerta está abierta | Identificación + E1 | `BLOQUEADO_INTERBLOQUEO` |
| V6 | Autorización durante una alarma | Identificación + E1 | `BLOQUEADO_ALARMA` hasta el `reset` |
| V7 | Identificación no responde a tiempo | Identificación + E1 | Se trata como rechazo; no abre ninguna puerta |
| V8 | Ciclo completo: entrar al laboratorio | Todos | Exterior → cruce → cierra → interior → cruce → cierra |

## 5. Resultados

Se llena durante la sesión (subtarea E1-76).

| ID | Fecha | ✔ / ✘ | Observaciones | Issue en Jira |
| :--- | :--- | :---: | :--- | :--- |
| V1 | | | | |
| V2 | | | | |
| V3 | | | | |
| V4 | | | | |
| V5 | | | | |
| V6 | | | | |
| V7 | | | | |
| V8 | | | | |

**Validó (Equipo 1):** ____________________ **Validó (Identificación):** ____________________

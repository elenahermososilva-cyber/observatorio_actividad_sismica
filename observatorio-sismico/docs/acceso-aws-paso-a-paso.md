# Acceso remoto a PostgreSQL mediante AWS y dashboard en Jupyter

## 1. Objetivo

Partiendo del observatorio sísmico ya terminado:

1. Llevar la base de datos PostgreSQL a un ordenador en la nube de AWS.
2. Acceder a ella **de forma remota y segura** desde mi PC.
3. Crear con esos datos un **dashboard** en un cuaderno de Jupyter.

En una frase: *copié mi base de datos a una instancia EC2, donde PostgreSQL corre en Docker sin estar expuesto a Internet; entro por un túnel SSH con mi par de claves, y Jupyter consulta los datos a través de ese túnel.*

## 2. El esquema completo

### 2.1 Cómo viaja una consulta (funcionamiento)

```text
 MI PC (Windows)                                      AWS
┌──────────────────────────────────┐                 ┌──────────────────────────────────┐
│  Navegador                       │                 │  EC2 "observatorio-bastion"      │
│     │  http://127.0.0.1:8888     │                 │  Ubuntu 24.04                    │
│     ▼                            │                 │                                  │
│  ┌────────────────────────┐      │                 │   Security Group:                │
│  │ Docker: Jupyter (8888) │      │                 │   solo puerto 22, solo mi IP     │
│  │ dashboard.ipynb        │      │                 │                                  │
│  └───────────┬────────────┘      │                 │                                  │
│              │ host.docker.      │                 │                                  │
│              │ internal:5432     │                 │                                  │
│              ▼                   │   TÚNEL SSH     │   ┌──────────────┐               │
│   127.0.0.1:5432  (ssh -L) ══════╪═════════════════╪══▶│ SSH (22)     │               │
│        clave PRIVADA (.pem)      │    cifrado      │   │ clave PÚBLICA│               │
└──────────────────────────────────┘                 │   └──────┬───────┘               │
                                                     │          │ 127.0.0.1:5432        │
                                                     │          ▼                       │
                                                     │  ┌────────────────────────┐      │
                                                     │  │ Docker: postgres:17.2  │      │
                                                     │  │ base "observatorio"    │      │
                                                     │  └────────────────────────┘      │
                                                     └──────────────────────────────────┘
```

Recorrido de una consulta:

1. Una celda del cuaderno pide datos a `host.docker.internal:5432`, que desde el contenedor significa «el puerto 5432 de mi PC».
2. En ese puerto está escuchando el programa `ssh` (el túnel).
3. `ssh` cifra la petición y la envía a la EC2 por el puerto 22.
4. La EC2 la descifra y la entrega a su propio `127.0.0.1:5432`.
5. El PostgreSQL de Docker responde y el resultado vuelve por el mismo camino.

### 2.2 Cómo llegaron los datos a AWS (se hace una sola vez)

```text
 MI PC                                                       AWS (EC2)
 PostgreSQL local          carpeta                carpeta                  PostgreSQL nuevo
 (Docker)      ──pg_dump──▶ backup_observatorio ──scp──▶ backup_observatorio ──pg_restore──▶ (Docker)
                  Backup      (formato directory)  (por SSH)                   Restore
```

## 3. Qué función tiene cada parte

| Parte | Dónde está | Función |
|---|---|---|
| PostgreSQL local | Mi PC, Docker | Base original del proyecto, alimentada por el productor y el consumidor |
| `pg_dump` | Contenedor de PostgreSQL | Hace la copia de seguridad |
| `backup_observatorio/` | PC y EC2 | La copia: `toc.dat` (índice) y ficheros `.dat.gz` (datos comprimidos) |
| AWS | Nube de Amazon | Proveedor que alquila el ordenador remoto |
| EC2 | AWS | El ordenador virtual (Ubuntu 24.04) |
| Bastión | La misma EC2 | La única puerta de entrada: todo el acceso pasa por ella mediante SSH |
| Security Group | AWS | Cortafuegos: solo deja entrar SSH (puerto 22) desde mi IP |
| Clave pública | Dentro de la EC2 | La «cerradura» |
| Clave privada `observatorio-key.pem` | `C:\Users\pelop\.ssh\` | La «llave». No se comparte ni se sube a Git |
| SSH | PC ↔ EC2 | Conexión cifrada para manejar la EC2 |
| `scp` | PC → EC2 | Copia ficheros a través de SSH |
| Túnel SSH (`-L`) | PC ↔ EC2 | Hace que la base remota se vea como si estuviera en mi PC |
| Docker en la EC2 | AWS | Ejecuta PostgreSQL sin instalarlo directamente |
| `compose.yaml` (EC2) | `~/observatorio/` | Receta del contenedor: versión, puerto y volúmenes |
| `.env` (EC2) | `~/observatorio/` | Usuario, contraseña y nombre de la base |
| Volumen `pgdata` | EC2 | Conserva los datos aunque el contenedor se apague |
| `pg_restore` | EC2 | Reconstruye la base a partir de la copia |
| Jupyter | Mi PC, Docker | Cuaderno web donde se ejecuta el código Python |
| `dashboard.ipynb` | `notebooks/` | El dashboard |

### Puertos

| Puerto | Uso | ¿Visible desde Internet? |
|---|---|---|
| 22 (EC2) | SSH y túnel | Sí, **solo desde mi IP** |
| 5432 (EC2) | PostgreSQL | **No**, solo dentro de la EC2 |
| 5432 (mi PC) | Entrada del túnel | No |
| 8888 (mi PC) | Jupyter | No |

## 4. Paso a paso de lo realizado

Prompts: `PS C:\...>` es mi PC; `ubuntu@ip-...$` es la EC2. `TU_IP_PUBLICA` representa la IP pública de la instancia.

### Paso 1. Copia de seguridad de la base local

*Dónde: mi PC, en `observatorio-sismico/`.*

```powershell
docker compose exec postgres pg_dump -U observatorio -d observatorio -Fd -j 4 -f /tmp/backup_observatorio
docker compose cp postgres:/tmp/backup_observatorio ./backup_observatorio
```

- La primera orden crea la copia dentro del contenedor. `-Fd` es el formato *directory* y `-j 4` usa cuatro tareas en paralelo.
- La segunda la saca a mi PC.
- Añadí `backup_observatorio/` al `.gitignore` para no subir los datos a Git.

**Resultado:** carpeta `backup_observatorio/` (29-11-2026).

### Paso 2. Cuenta de AWS e instancia EC2

*Dónde: consola web de AWS.*

| Ajuste | Valor |
|---|---|
| Región | Europe (Ireland), `eu-west-1` |
| Nombre | `observatorio-bastion` |
| Sistema | Ubuntu Server 24.04 LTS |
| Tipo | `t3.micro` / `t2.micro` (capa gratuita) |
| Par de claves | `observatorio-key`, RSA, `.pem` |
| Security Group | `observatorio-sg`: SSH (22) desde *My IP* |
| Disco | 20 GiB gp3 |

También forman parte de este paso la verificación en dos pasos (MFA) y una alerta de gasto en AWS Budgets.

### Paso 3. Proteger la clave y conectar por SSH

*Dónde: mi PC.*

```powershell
mkdir "$env:USERPROFILE\.ssh" -Force
Move-Item "$env:USERPROFILE\Downloads\observatorio-key.pem" "$env:USERPROFILE\.ssh\observatorio-key.pem"
$key = "$env:USERPROFILE\.ssh\observatorio-key.pem"
icacls $key /inheritance:r
icacls $key /grant:r "$($env:USERNAME):(R)"
ssh -o ServerAliveInterval=60 -i $key ubuntu@TU_IP_PUBLICA
```

- Moví la clave a `.ssh`, fuera de OneDrive.
- `icacls` deja que solo mi usuario pueda leerla.
- `ssh -i` me conecta usando la clave. `whoami` respondió `ubuntu`.

### Paso 4. Instalar Docker en la EC2

*Dónde: EC2.*

```bash
sudo apt update
sudo apt -y upgrade
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker ubuntu
exit                          # y volver a conectar
docker run --rm hello-world   # comprobación
```

- Actualiza el sistema, instala Docker y permite usarlo sin `sudo`.

### Paso 5. Arrancar PostgreSQL en la EC2

*Dónde: EC2.*

```bash
mkdir -p ~/observatorio/backup_observatorio
cd ~/observatorio
```

Fichero `.env` (la contraseña real no se escribe aquí), protegido con `chmod 600 .env`:

```text
POSTGRES_DB=observatorio
POSTGRES_USER=observatorio
POSTGRES_PASSWORD=<contraseña>
```

Fichero `compose.yaml`:

```yaml
services:
  postgres:
    image: postgres:17.2              # misma versión que en local
    restart: unless-stopped           # se enciende sola al reiniciar la máquina
    env_file: .env
    ports:
      - "127.0.0.1:5432:5432"         # solo accesible desde la propia EC2
    volumes:
      - pgdata:/var/lib/postgresql/data    # datos permanentes
      - ./backup_observatorio:/backup:ro   # la copia, en solo lectura
volumes:
  pgdata:
```

```bash
docker compose up -d
docker compose exec postgres pg_isready -U observatorio
```

**Resultado:** `accepting connections`.

### Paso 6. Subir la copia y restaurarla

*En mi PC:*

```powershell
scp -i $key -r .\backup_observatorio ubuntu@TU_IP_PUBLICA:observatorio/
```

*En la EC2:*

```bash
cd ~/observatorio
docker compose exec postgres pg_restore -U observatorio -d observatorio --no-owner --exit-on-error /backup
docker compose exec postgres psql -U observatorio -d observatorio -c "SELECT count(*) FROM historico.event_current;"
```

- `scp` sube la carpeta por SSH.
- `pg_restore` reconstruye esquemas, tablas, índices y datos. `--no-owner` no copia los propietarios originales.

### Paso 7. Abrir el túnel SSH

*Dónde: mi PC, en una ventana que se deja abierta.*

```powershell
ssh -o ServerAliveInterval=60 -o ExitOnForwardFailure=yes -i $key -N -L 5432:127.0.0.1:5432 ubuntu@TU_IP_PUBLICA
```

| Parte | Función |
|---|---|
| `-L 5432:127.0.0.1:5432` | El puerto 5432 de mi PC lleva al 5432 interno de la EC2 |
| `-N` | Solo túnel, sin consola remota |
| `ServerAliveInterval=60` | Evita cortes por inactividad |
| `ExitOnForwardFailure=yes` | Avisa si el túnel no se puede crear |

Comprobación desde otra ventana (pide la contraseña):

```powershell
docker run --rm -it postgres:17.2 psql -h host.docker.internal -p 5432 -U observatorio -d observatorio -c "SELECT count(*) FROM historico.event_current;"
```

**Resultado:** devuelve el número de eventos de la base **de AWS**.

### Paso 8. Dashboard en Jupyter

*Dónde: mi PC.*

```powershell
cd "C:\Users\pelop\OneDrive\Documentos\VS PROYECTOS\observatorio_actividad_sismica\observatorio-sismico"
mkdir notebooks -Force
docker run --rm -p 127.0.0.1:8888:8888 -v "${PWD}\notebooks:/home/jovyan/work" quay.io/jupyter/scipy-notebook
```

Se abre la dirección con `token` que aparece en la terminal. El cuaderno `work/dashboard.ipynb` tiene cuatro celdas:

| Celda | Qué hace |
|---|---|
| 1 | Instala `plotly` (gráficas) y `psycopg` (conector de PostgreSQL) |
| 2 | Pide la contraseña sin guardarla y conecta con `postgresql+psycopg://observatorio:***@host.docker.internal:5432/observatorio` |
| 3 | Consulta `historico.event_current` y `live.event_current`, unidas con `ref.dim_country` para obtener el país |
| 4 | Define el dashboard con tres filtros y cinco gráficas |

**Datos cargados desde AWS:**

| Conjunto | Eventos | Periodo (UTC) |
|---|---|---|
| Histórico 2025 | 18.302 | 01-01-2025 a 31-12-2025 |
| Recientes (live) | 2.483 | 16-11-2026 a 29-11-2026 |

Los datos «live» son una **foto del momento de la copia**: la base de AWS no se actualiza sola.

**El dashboard:**

- Filtros: conjunto de datos, magnitud mínima y país (incluye «Sin país asignado»).
- Cifras resumen: número de eventos, magnitud máxima y mediana, profundidad mediana.
- Gráficas:
  1. Mapa de epicentros, coloreado por magnitud.
  2. Eventos por día.
  3. Distribución de magnitudes.
  4. Los 10 países con más eventos.
  5. Magnitud frente a profundidad.
- Los eventos sin magnitud no se muestran, porque no cumplen el filtro de magnitud mínima.

## 5. Estructura de la base de datos que se consulta

| Esquema | Contenido |
|---|---|
| `historico` | Terremotos de 2025 |
| `live` | Terremotos recibidos en directo del USGS |
| `demo`, `replay` | Datos sintéticos y de reproducción |
| `ref` | Catálogo de países (`dim_country`) |
| `ingest` | Estado del productor y registro de extracciones |

Columnas usadas de `event_current` (una fila por terremoto, en su versión más reciente): `event_id`, `time_ms` (fecha en milisegundos Unix), `mag`, `depth_km`, `lon`, `lat`, `place` y `country_id`.

## 6. Problemas que tuve y cómo se resolvieron

| Problema | Causa | Solución |
|---|---|---|
| `icacls`: «no puede encontrar la ruta» | La clave seguía en *Descargas* | Moverla a `.ssh` |
| `client_loop: send disconnect: Connection reset` | La conexión SSH se cortó | Reconectar, añadiendo `ServerAliveInterval=60` |

## 7. Cómo volver a encenderlo todo

1. AWS: **EC2 → Instance state → Start**. PostgreSQL arranca solo.
2. Copiar la **IP pública nueva** (cambia al parar y encender).
3. Si mi IP de casa o la red han cambiado: en `observatorio-sg`, actualizar la regla SSH a *My IP*.
4. Abrir el túnel:

   ```powershell
   $key = "$env:USERPROFILE\.ssh\observatorio-key.pem"
   ssh -o ServerAliveInterval=60 -o ExitOnForwardFailure=yes -i $key -N -L 5432:127.0.0.1:5432 ubuntu@TU_IP_PUBLICA
   ```

5. Arrancar Jupyter (comandos del paso 8) con Docker Desktop abierto.
6. En el cuaderno, ejecutar las celdas 1, 2, 3 y 4 en orden.

Para apagar: `Ctrl+C` en Jupyter y en el túnel, y **Stop** en la instancia (nunca *Terminate*, que la borra).

> **En otra red (por ejemplo, en clase)** la IP pública cambia, así que hay que hacer el punto 3 antes de conectar. Algunas redes bloquean el puerto 22.

## 8. Medidas de seguridad

- PostgreSQL no está publicado en Internet.
- Solo está abierto el puerto 22, limitado a mi IP.
- El acceso es con clave privada, no con contraseña.
- El tráfico entre mi PC y AWS va cifrado por SSH.
- La contraseña no está escrita en el cuaderno ni en Git.
- La copia de la base está excluida de Git.

## 9. Relación con el esquema de la pizarra

| En la pizarra | ¿Lo usé? | Dónde |
|---|---|---|
| AWS → EC2 → bastión | Sí | Paso 2 |
| Par de claves SSH (pública y privada) | Sí | Pasos 2 y 3 |
| `ssh -i ….pem` | Sí | Paso 3 |
| Docker 5432 | Sí | Pasos 4 y 5 |
| Backup (directory) y Restore | Sí | Pasos 1 y 6 |
| Túnel 5432 → `127.0.0.1:5432` | Sí | Paso 7 |
| `postgresql://usuario:clave@host/bd` | Sí | Paso 8 |
| Jupyter (8888) con Docker | Sí | Paso 8 |
| pgAdmin | No | Podría usar el mismo túnel |
| VS Code Remote-SSH | No | Alternativa para conectar |
| Supabase / Pool Session | No | Otra alternativa en la nube |
| `ngrok tcp 5432` (tachado) | No | Expondría la base a Internet |

## 10. Preguntas que me pueden hacer

**¿Por qué no abres el puerto 5432 en AWS?**
Cualquiera en Internet podría intentar entrar en la base. Con el túnel solo entra quien tiene la clave privada.

**¿Qué diferencia hay entre la clave pública y la privada?**
La pública está en el servidor y solo sirve para comprobar identidades. La privada la tengo yo y demuestra que soy quien dice ser. Con la pública no se puede obtener la privada.

**¿Qué es un bastión?**
Una máquina que hace de única puerta de entrada. Lo habitual es que dé paso a otras máquinas privadas; en mi caso, por simplicidad, la misma EC2 es el bastión y aloja la base de datos.

**¿Por qué `127.0.0.1` en la EC2 y `host.docker.internal` en Jupyter?**
`127.0.0.1` significa «esta misma máquina». Jupyter está dentro de un contenedor, donde `127.0.0.1` sería el propio contenedor; `host.docker.internal` apunta a mi PC, que es donde está el túnel.

**¿Los datos de AWS son los mismos que los de tu PC?**
Son una copia del momento del backup. Para actualizarlos habría que repetir la copia y la restauración en una base vacía.

**¿Qué pasa si cierras el túnel?**
Jupyter deja de poder consultar la base (`connection refused`). Los datos ya cargados en memoria siguen disponibles hasta cerrar o reiniciar el cuaderno.

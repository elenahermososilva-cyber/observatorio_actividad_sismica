# Cuadro de mando en Jupyter sobre PostgreSQL en AWS (Learner Lab)

Recorrido: `Jupyter (PC)` → `127.0.0.1:5432` → túnel SSH → `EC2 en AWS` → `PostgreSQL en Docker`.

En los comandos, sustituye `<IP>` (sin los signos `<` `>`) por la **Public IPv4 address** de tu instancia.
No escribas contraseñas, tokens ni claves en este repositorio.

## Esquema de la pizarra

| Pizarra | Significado |
|---|---|
| AWS → EC2 | Servidor Linux virtual en Amazon |
| bastión | Único punto de entrada, solo por SSH |
| Par de claves SSH, `.pem` | AWS guarda la pública; tú descargas la privada |
| docker 5432 | PostgreSQL en Docker dentro de la EC2 |
| `ssh -i ….pem`, túnel, `127.0.0.1:5432` | El PC ve la base de datos remota como local |
| Local: Docker / Jupyter 8888 | Jupyter en tu PC |
| `postgresql://usr:pwd@host/bd` | Cadena de conexión |
| Backup (directory) / Restore | `pg_dump -Fd` y `pg_restore` |
| VS Code Remote-SSH | Opcional, para trabajar dentro de la EC2 |
| ngrok tcp, Supabase, pgAdmin | Alternativas que no se usan aquí |

## 0. Preparar el ordenador

Usa un ordenador y una red que permitan SSH saliente (muchos equipos de empresa lo bloquean):

```powershell
Test-NetConnection github.com -Port 22    # TcpTestSucceeded debe ser True
```

Instala Docker Desktop, VS Code (extensiones **Python** y **Jupyter**), Python 3.11 o superior y Git. Clona el repositorio.

## 1. Preparar los datos locales

Con Docker Desktop abierto, desde `observatorio-sismico/`:

```powershell
cp .env.example .env     # editar POSTGRES_PASSWORD y DATABASE_URL (misma clave)
docker compose up --build -d
docker compose ps
docker compose run --rm --no-deps producer python -m backend.producer.history_download
docker compose run --rm --no-deps consumer python -m backend.consumer.history_loader
```

Los datos *live* acumulados en otro ordenador no se recuperan con estos comandos.

## 2. Entrar en AWS Academy Learner Lab

1. Primera vez: acepta la invitación del correo (**Get Started**) y crea la contraseña.
2. Entra en https://awsacademy.instructure.com y abre el curso **AWS Academy Learner Lab**.
3. **Modules → Launch AWS Academy Learner Lab** (la primera vez, **I Agree**).
4. **Start Lab**, espera el círculo verde junto a **AWS** y púlsalo.
5. Región: **N. Virginia (us-east-1)**.
6. Desactiva la traducción automática del navegador (muestra `Running` como `In progress`).

No pulses **Reset**: borra todo lo creado. La sesión dura 4 horas.

## 3. Crear el par de claves

**EC2 → Key Pairs → Create key pair**: nombre `observatorio-aws`, tipo RSA, formato `.pem`.
Solo se descarga una vez; descárgala en el ordenador que vayas a usar.

Si ya existe una clave cuya `.pem` está en otro equipo, crea otra (`observatorio-aws-2`),
termina la instancia antigua y lanza una nueva con la clave nueva. Ajusta el nombre en los comandos.

## 4. Lanzar la instancia

**EC2 → Instances → Launch instances**

- Name: `observatorio-bastion`
- AMI: Ubuntu Server 24.04 LTS
- Instance type: `t3.micro`
- Key pair: la del paso 3
- Network settings: IP pública activada; security group nuevo `observatorio-sg` con una sola regla: **SSH, 22, My IP**. No abras el 5432 ni el 8888.
- Storage: 20 GiB gp3

Espera a **Running** y **3/3 checks passed**. Copia la IP pública.

## 5. Preparar la clave y conectar

```powershell
New-Item -ItemType Directory -Force "$HOME\.ssh"
Move-Item "$HOME\Downloads\observatorio-aws.pem" "$HOME\.ssh\observatorio-aws.pem"
$key = "$HOME\.ssh\observatorio-aws.pem"
icacls $key /inheritance:r
icacls $key /grant:r "$($env:USERNAME):(R)"
ssh -i $key ubuntu@<IP>
```

Responde `yes` la primera vez. El prompt `ubuntu@ip-...` indica que estás dentro.

Opcional, en `$HOME\.ssh\config` (sin extensión):

```
Host observatorio-aws
    HostName <IP>
    User ubuntu
    IdentityFile ~/.ssh/observatorio-aws.pem
    LocalForward 5432 127.0.0.1:5432
```

## 6. Instalar Docker en la EC2

Dentro de la EC2:

```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker ubuntu
exit
```

Vuelve a conectar y prueba con `docker run --rm hello-world`.

## 7. Copia de seguridad (en tu PC)

Desde `observatorio-sismico/`. Si ya existe la carpeta `backup_observatorio`, bórrala o renómbrala antes.

```powershell
docker compose exec postgres pg_dump -U observatorio -d observatorio -Fd -f /tmp/backup_observatorio
docker compose cp postgres:/tmp/backup_observatorio ./backup_observatorio
docker compose exec postgres rm -rf /tmp/backup_observatorio
scp -i "$HOME\.ssh\observatorio-aws.pem" -r .\backup_observatorio ubuntu@<IP>:~/
```

## 8. PostgreSQL en la EC2 y restauración

Dentro de la EC2, cambiando la contraseña:

```bash
docker volume create pgdata

docker run -d --name postgres --restart unless-stopped \
  -e POSTGRES_DB=observatorio \
  -e POSTGRES_USER=observatorio \
  -e POSTGRES_PASSWORD='CAMBIA_ESTA_CLAVE' \
  -p 127.0.0.1:5432:5432 \
  -v pgdata:/var/lib/postgresql/data \
  -v ~/backup_observatorio:/backup:ro \
  postgres:17.2

docker exec postgres pg_isready -U observatorio -d observatorio   # repetir hasta "accepting connections"
docker exec postgres pg_restore -U observatorio -d observatorio --no-owner -j 2 /backup
docker exec postgres psql -U observatorio -d observatorio -c "select 'live' as esquema, count(*) from live.event_current union all select 'historico', count(*) from historico.event_current;"
```

Usuario de solo lectura (opcional): abre `docker exec -it postgres psql -U observatorio -d observatorio` y ejecuta:

```sql
CREATE ROLE dashboard LOGIN PASSWORD 'OTRA_CLAVE';
GRANT USAGE ON SCHEMA live, historico, ref TO dashboard;
GRANT SELECT ON ALL TABLES IN SCHEMA live, historico, ref TO dashboard;
```

## 9. Abrir el túnel (en tu PC, dejar la ventana abierta)

```powershell
ssh -i "$HOME\.ssh\observatorio-aws.pem" -N -L 5432:127.0.0.1:5432 ubuntu@<IP>
```

Parece que se queda colgado: es normal. Si el 5432 local está ocupado, usa `-L 15432:127.0.0.1:5432`
y `port=15432` en el cuaderno. Comprobación desde otra ventana: `Test-NetConnection 127.0.0.1 -Port 5432`.

## 10. Preparar Jupyter

Desde `observatorio-sismico/`:

```powershell
New-Item -ItemType Directory -Force .\notebooks
python -m venv .venv-dashboard
.\.venv-dashboard\Scripts\Activate.ps1
pip install jupyterlab ipykernel pandas sqlalchemy "psycopg[binary]" plotly nbformat ipywidgets
```

Si falla la activación: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
Añade `.venv-dashboard/` y `*.pem` al `.gitignore`.
En VS Code crea `notebooks/dashboard_sismico.ipynb` y elige el kernel `.venv-dashboard`.

## 11. Celdas del cuaderno

**1. Conexión**

```python
import getpass
import pandas as pd
import plotly.express as px
from IPython.display import display, Markdown
from sqlalchemy import create_engine, text
from sqlalchemy.engine import URL

url = URL.create(
    "postgresql+psycopg",
    username="observatorio",          # o "dashboard"
    password=getpass.getpass("Contraseña de PostgreSQL en AWS: "),
    host="127.0.0.1", port=5432,      # túnel SSH
    database="observatorio",
)
engine = create_engine(url)

with engine.connect() as c:
    print(c.execute(text("select current_database(), inet_server_addr(), version()")).fetchone())

def q(sql, **params):
    return pd.read_sql(text(sql), engine, params=params)
```

**2. Carga de datos**

```python
ESQUEMA = "historico"   # "historico" = catálogo 2025 · "live" = tiempo real
assert ESQUEMA in {"live", "historico"}

eventos = q(f"""
    select e.event_id,
           to_timestamp(e.time_ms / 1000.0)         as fecha,
           e.mag, e.mag_type, e.depth_km, e.lat, e.lon, e.place,
           coalesce(c.name_es, 'Sin país asignado') as pais,
           c.continent                              as continente
    from {ESQUEMA}.event_current e
    left join ref.dim_country c using (country_id)
    where e.event_type = 'earthquake'
""")
print(len(eventos), "terremotos cargados")
eventos.head()
```

**3. Indicadores**

```python
con_pais = (eventos["pais"] != "Sin país asignado").mean() * 100
display(Markdown(f"""
## Observatorio sísmico · esquema `{ESQUEMA}`
| Terremotos | Magnitud máx. | Magnitud media | Profundidad media | Con país asignado | Periodo |
|---|---|---|---|---|---|
| **{len(eventos):,}** | **{eventos.mag.max():.1f}** | **{eventos.mag.mean():.2f}** | **{eventos.depth_km.mean():.1f} km** | **{con_pais:.1f} %** | {eventos.fecha.min():%d/%m/%Y} – {eventos.fecha.max():%d/%m/%Y} |
"""))
```

**4. Actividad diaria**

```python
diario = eventos.set_index("fecha").resample("D").size().rename("terremotos").reset_index()
px.line(diario, x="fecha", y="terremotos", title="Terremotos por día").show()
```

**5. Magnitudes**

```python
px.histogram(eventos.dropna(subset=["mag"]), x="mag", nbins=50,
             title="Distribución de magnitudes").show()
```

**6. Países**

```python
top = (eventos[(eventos.mag >= 4.5) & (eventos.pais != "Sin país asignado")]
       .groupby("pais").size().nlargest(10).sort_values().reset_index(name="terremotos"))
px.bar(top, x="terremotos", y="pais", orientation="h",
       title="Top 10 países con terremotos M ≥ 4.5").show()
```

**7. Mapa**

```python
fuertes = eventos[eventos.mag >= 4.5]
px.scatter_geo(fuertes, lat="lat", lon="lon", color="depth_km", size="mag",
               hover_name="place", hover_data=["fecha", "mag", "pais"],
               projection="natural earth", color_continuous_scale="Viridis_r",
               title=f"Epicentros M ≥ 4.5 ({len(fuertes):,})").show()
```

**8. Profundidad y magnitud**

```python
datos = eventos.dropna(subset=["mag", "depth_km"])
px.scatter(datos.sample(min(20000, len(datos))), x="mag", y="depth_km", opacity=0.3,
           title="Profundidad vs magnitud").update_yaxes(autorange="reversed").show()
```

**9. Calidad (cuarentena)**

```python
cuarentena = q(f"select reason as motivo, count(*) as registros from {ESQUEMA}.quarantine_record group by reason order by 2 desc")
display(cuarentena)
if len(cuarentena):
    px.bar(cuarentena, x="motivo", y="registros", title="Cuarentena por motivo").show()
```

**10. Filtro interactivo**

```python
import ipywidgets as w

@w.interact(mag_min=w.FloatSlider(min=0, max=8, step=0.5, value=5),
            pais=["(todos)"] + sorted(eventos.pais.unique()))
def filtrar(mag_min, pais):
    d = eventos[eventos.mag >= mag_min]
    if pais != "(todos)":
        d = d[d.pais == pais]
    print(f"{len(d):,} terremotos")
    display(d.sort_values("mag", ascending=False)[["fecha", "mag", "depth_km", "pais", "place"]].head(15))
```

**11. Cerrar**

```python
engine.dispose()
```

Exportar sin código:

```powershell
jupyter nbconvert --to html --no-input notebooks\dashboard_sismico.ipynb
```

## Rutina de cada sesión

1. **Start Lab** → **AWS** → comprobar que la instancia está en `Running`.
2. Copiar la IP pública (cambia al parar y arrancar).
3. Si cambió tu red, actualizar la regla SSH a **My IP**.
4. Abrir el túnel y ejecutar el cuaderno.
5. Al terminar: **Instance state → Stop** y **End Lab**.

Tras la corrección de la práctica: **Instance state → Terminate**.

## Problemas habituales

| Síntoma | Solución |
|---|---|
| `hostname contains invalid characters` | Sustituir `<IP>` por la IP real |
| `Connection timed out` | Revisar estado, IP, regla My IP y si la red bloquea el puerto 22 |
| `UNPROTECTED PRIVATE KEY FILE` | Repetir los comandos `icacls` |
| `Permission denied (publickey)` | Clave equivocada o usuario distinto de `ubuntu` |
| `connection refused` en 127.0.0.1:5432 | Abrir el túnel; en la EC2, `docker start postgres` |
| `password authentication failed` | Usar la contraseña definida en el paso 8 |
| `permission denied ... Docker daemon` | Salir y volver a entrar en la EC2 |

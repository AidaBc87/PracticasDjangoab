# Práctica Guiada: CRUD en Django desde Cero
**Tecnologías:** Python, Django y SQLite  
---

## ¿Qué vas a construir?

Un **CRUD** (**C**reate, **R**ead, **U**pdate, **D**elete) es una aplicación web que realiza las cuatro operaciones básicas con una base de datos:

| Operación | Acción en la página | Ruta URL | Vista en `pendientes/views.py` |
| :--- | :--- | :--- | :--- |
| **Create** (Crear) | Agregar un pendiente nuevo desde un formulario | `/agregar/` | `agregar_pendiente` |
| **Read** (Leer) | Mostrar todos los pendientes guardados | `/` | `lista_pendientes` |
| **Update** (Actualizar) | Editar el título, materia o estado de un pendiente | `/<int:pk>/editar/` | `editar_pendiente` |
| **Delete** (Eliminar) | Confirmar y borrar un pendiente de la base de datos | `/<int:pk>/borrar/` | `borrar_pendiente` |

---

## Paso 1: Crear el entorno virtual, el proyecto y la aplicación

Crea una carpeta con el nombre CRUD1, luego inicia Visual Studio Code, abre la carpeta. 
Abre una terminal en una carpeta de trabajo nueva y ejecuta los siguientes comandos:

```bash
python -m venv .venv

# Activar entorno virtual en Windows:
.venv\Scripts\activate

pip install django
django-admin startproject agenda .
python manage.py startapp pendientes
```

### ¿Qué hace cada comando?
* `python -m venv .venv`: Crea un entorno virtual aislado para instalar paquetes sin afectar otros proyectos de tu computadora.
* `pip install django`: Instala el framework Django dentro del entorno virtual.
* `django-admin startproject agenda .`: Crea la carpeta de configuración general del proyecto (`agenda`).
* `python manage.py startapp pendientes`: Crea la aplicación `pendientes`, donde programarás los modelos, vistas, formularios y plantillas.

### Registrar la aplicación en `agenda/settings.py`
Abre el archivo `agenda/settings.py`, busca la lista `INSTALLED_APPS` y agrega `"pendientes"` al final:

```python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "pendientes",
]
```

> **Nota:** Registrar `"pendientes"` le indica a Django que debe incluir esta aplicación cuando cree tablas en la base de datos o busque plantillas HTML.

---

## Paso 2: Crear el Modelo y generar la tabla en SQLite

Edita el archivo `pendientes/models.py` para definir la estructura de los datos que se guardarán en la base de datos:

```python
from django.db import models


class Pendiente(models.Model):
    titulo = models.CharField(max_length=120)
    materia = models.CharField(max_length=60)
    entregado = models.BooleanField(default=False)

    def __str__(self):
        return f"{self.titulo} ({self.materia})"
```

### Explicación de cada línea
* `class Pendiente(models.Model):` Crea una tabla en SQLite llamada `pendientes_pendiente`.
* `CharField(max_length=120)`: Campo para texto corto con un máximo de 120 caracteres.
* `BooleanField(default=False)`: Campo de verdadero o falso (`True` / `False`) que inicia en `False` por defecto.
* `def __str__(self):`: Define cómo se mostrará el registro en texto legible dentro del panel de administración o la consola.

### Aplicar las migraciones
Ejecuta en la terminal:

```bash
python manage.py makemigrations
python manage.py migrate
```

* `makemigrations`: Prepara las instrucciones de cambios en la base de datos a partir de `models.py`.
* `migrate`: Ejecuta esas instrucciones y crea la tabla dentro del archivo `db.sqlite3`.

---

## Paso 3: Crear el Formulario (`ModelForm`)

Crea un archivo nuevo llamado `pendientes/forms.py` con el siguiente código:

```python
from django import forms
from .models import Pendiente


class PendienteForm(forms.ModelForm):
    class Meta:
        model = Pendiente
        fields = ["titulo", "materia", "entregado"]
```

### Explicación
* `forms.ModelForm`: Genera automáticamente los campos de un formulario HTML tomando como base el modelo `Pendiente`.
* `fields`: Lista de columnas del modelo que el usuario podrá llenar o editar.

---

## Paso 4: Programar las cuatro vistas del CRUD

Abre `pendientes/views.py` y escribe las funciones para **Leer**, **Crear**, **Editar** y **Borrar**:

```python
from django.shortcuts import get_object_or_404, redirect, render
from .forms import PendienteForm
from .models import Pendiente


# READ (Leer todos los pendientes)
def lista_pendientes(request):
    pendientes = Pendiente.objects.all()
    return render(request, "pendientes/lista.html", {"pendientes": pendientes})


# CREATE (Crear un pendiente nuevo)
def agregar_pendiente(request):
    if request.method == "POST":
        form = PendienteForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("lista_pendientes")
    else:
        form = PendienteForm()
    return render(request, "pendientes/formulario.html", {"form": form, "modo": "Agregar"})


# UPDATE (Editar un pendiente existente)
def editar_pendiente(request, pk):
    pendiente = get_object_or_404(Pendiente, pk=pk)
    if request.method == "POST":
        form = PendienteForm(request.POST, instance=pendiente)
        if form.is_valid():
            form.save()
            return redirect("lista_pendientes")
    else:
        form = PendienteForm(instance=pendiente)
    return render(request, "pendientes/formulario.html", {"form": form, "modo": "Editar"})


# DELETE (Borrar un pendiente existente)
def borrar_pendiente(request, pk):
    pendiente = get_object_or_404(Pendiente, pk=pk)
    if request.method == "POST":
        pendiente.delete()
        return redirect("lista_pendientes")
    return render(request, "pendientes/confirmar_borrar.html", {"pendiente": pendiente})
```

### Explicación de las instrucciones clave
* `Pendiente.objects.all()`: Consulta todos los registros almacenados en la tabla `Pendiente`.
* `request.method == "POST"`: Comprueba si el usuario envió información mediante un formulario. Si entra por primera vez a la URL, el método es `GET`.
* `form.is_valid()`: Valida que los datos escritos cumplan las reglas del modelo antes de guardar.
* `form.save()`: Guarda el registro nuevo o actualiza el existente en SQLite.
* `get_object_or_404(Pendiente, pk=pk)`: Busca el registro por su identificador único (`pk`). Si no existe, muestra una página de error `404`.
* `instance=pendiente`: Indica que se está editando un registro existente en lugar de crear uno nuevo.
* `redirect("lista_pendientes")`: Redirige al navegador hacia la página principal después de guardar o borrar.

---

## Paso 5: Crear las Plantillas HTML

Dentro de la carpeta `pendientes/`, crea la ruta de carpetas `templates/pendientes/` y guarda los siguientes tres archivos HTML.

### 1. `pendientes/templates/pendientes/lista.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Pendientes de Clase</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 720px; margin: 2rem auto; padding: 0 1rem; }
    .item { border: 1px solid #cbd5e1; border-radius: 6px; padding: 0.8rem 1rem; margin-bottom: 0.75rem; }
    .acciones a { margin-right: 0.75rem; }
  </style>
</head>
<body>
  <h1>Pendientes de Clase</h1>
  <p><a href="{% url 'agregar_pendiente' %}">+ Agregar pendiente</a></p>

  {% for pendiente in pendientes %}
    <div class="item">
      <strong>{{ pendiente.titulo }}</strong> — {{ pendiente.materia }}
      <p>Estado: {% if pendiente.entregado %}Entregado{% else %}Pendiente{% endif %}</p>
      <div class="acciones">
        <a href="{% url 'editar_pendiente' pendiente.pk %}">Editar</a>
        <a href="{% url 'borrar_pendiente' pendiente.pk %}">Borrar</a>
      </div>
    </div>
  {% empty %}
    <p>Todavía no hay pendientes registrados.</p>
  {% endfor %}
</body>
</html>
```

* `{% url 'nombre_ruta' %}`: Genera automáticamente la dirección URL definida en `urls.py`.
* `{% for ... %} ... {% empty %} ... {% endfor %}`: Recorre la lista de pendientes; si la lista está vacía, muestra el texto dentro de `{% empty %}`.

### 2. `pendientes/templates/pendientes/formulario.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>{{ modo }} pendiente</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 560px; margin: 2rem auto; padding: 0 1rem; }
  </style>
</head>
<body>
  <h1>{{ modo }} pendiente</h1>
  <form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Guardar</button>
    <a href="{% url 'lista_pendientes' %}">Cancelar</a>
  </form>
</body>
</html>
```

* `{% csrf_token %}`: Token de seguridad obligatorio en Django para todos los formularios con `method="post"`.
* `{{ form.as_p }}`: Dibuja cada campo del `ModelForm` envuelto en etiquetas `<p>`.

### 3. `pendientes/templates/pendientes/confirmar_borrar.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Borrar pendiente</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 520px; margin: 2rem auto; padding: 0 1rem; }
  </style>
</head>
<body>
  <h1>Borrar pendiente</h1>
  <p>¿Confirmas borrar <strong>{{ pendiente.titulo }}</strong>?</p>
  <form method="post">
    {% csrf_token %}
    <button type="submit">Sí, borrar</button>
    <a href="{% url 'lista_pendientes' %}">Cancelar</a>
  </form>
</body>
</html>
```

---

## Paso 6: Conectar las URLs y probar el proyecto

### 1. Crear `pendientes/urls.py`
Crea el archivo `pendientes/urls.py` para definir las rutas de la aplicación:

```python
from django.urls import path
from . import views

urlpatterns = [
    path("", views.lista_pendientes, name="lista_pendientes"),
    path("agregar/", views.agregar_pendiente, name="agregar_pendiente"),
    path("<int:pk>/editar/", views.editar_pendiente, name="editar_pendiente"),
    path("<int:pk>/borrar/", views.borrar_pendiente, name="borrar_pendiente"),
]
```

* `<int:pk>`: Captura un número entero de la URL (por ejemplo, `/1/editar/`) y lo envía como parámetro `pk` a la vista.

### 2. Conectar en `agenda/urls.py`
Edita el archivo principal `agenda/urls.py` para enlazar las rutas de `pendientes`:

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("pendientes.urls")),
]
```

### 3. Encender el servidor y probar
En la terminal, inicia el servidor de desarrollo:

```bash
python manage.py runserver
```

Abre en tu navegador `http://127.0.0.1:8000/` y comprueba las cuatro operaciones:
1. **Create:** Haz clic en *+ Agregar pendiente*, llena los datos y pulsa *Guardar*.
2. **Read:** Verifica que el pendiente aparezca en la pantalla principal y se mantenga al recargar (`F5`).
3. **Update:** Pulsa *Editar*, marca la casilla *Entregado* y guarda los cambios.
4. **Delete:** Pulsa *Borrar* y confirma con *Sí, borrar*.

---

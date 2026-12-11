# Práctica guiada: Mi Agenda Escolar con Django

**Objetivo:** Crear una página web funcional que muestre tareas guardadas en una base de datos usando **Modelos, Vistas, Plantillas y URLs**.

---

## Fase 1: Preparar el entorno de trabajo (Terminal)

1. **Crea una carpeta para tu proyecto** en el Escritorio o Documentos llamada `practica_django` y ábrela en **Visual Studio Code**.
2. Abre la terminal dentro de VS Code (`Ctrl + Ñ` o en el menú *Terminal > Nueva terminal*).
3. **Crea y activa tu entorno virtual** (para aislar las herramientas de este proyecto):
   * Escribe y presiona Enter:
     ```bash
     python -m venv venv
     ```
   * Actívalo en Windows:
     ```bash
     venv\Scripts\activate
     ```
   *(Sabrás que funcionó porque aparecerá `(venv)` en verde al inicio de la línea).*
4. **Instala Django:**
   ```bash
   pip install django
   ```

---

## Fase 2: Crear el proyecto y la aplicación

1. **Crea el proyecto principal** llamado `escuela` (no olvides el punto al final para evitar carpetas duplicadas):
   ```bash
   django-admin startproject escuela .
   ```
2. **Crea la aplicación** donde vivirá nuestra agenda, llamada `tareas`:
   ```bash
   python manage.py startapp tareas
   ```
3. **Conecta la app con el proyecto:**
   * Abre el archivo `escuela/settings.py`.
   * Busca la lista llamada `INSTALLED_APPS` y agrega `'tareas',` al final:
     ```python
     INSTALLED_APPS = [
         'django.contrib.admin',
         'django.contrib.auth',
         'django.contrib.contenttypes',
         'django.contrib.sessions',
         'django.contrib.messages',
         'django.contrib.staticfiles',
         'tareas',  # <-- Agrega esta línea
     ]
     ```
   * Guarda el archivo (`Ctrl + S`).

---

## Fase 3: Los 4 Pilares de Django

### Pilar 1: El Modelo (`tareas/models.py`)
*Aquí definimos qué datos vamos a guardar (como crear las columnas de una tabla en Excel).*

1. Abre `tareas/models.py`, borra lo que tiene y escribe:
   ```python
   from django.db import models

   class Tarea(models.Model):
       materia = models.CharField(max_length=50)
       descripcion = models.TextField()
       entregada = models.BooleanField(default=False)

       def __str__(self):
           return f"{self.materia}: {self.descripcion}"
   ```
2. **Crea la base de datos** ejecutando estos dos comandos en la terminal:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

---

### Pilar 2: La Vista (`tareas/views.py`)
*Aquí programamos la lógica: pedimos las tareas a la base de datos y las mandamos a la página web.*

1. Abre `tareas/views.py`, borra lo que tiene y escribe:
   ```python
   from django.shortcuts import render
   from .models import Tarea

   def lista_tareas(request):
       mis_tareas = Tarea.objects.all()
       return render(request, 'tareas/index.html', {'tareas': mis_tareas})
   ```

---

### Pilar 3: La Plantilla (`tareas/templates/tareas/index.html`)
*Aquí diseñamos lo que el usuario verá en su navegador.*

1. Dentro de la carpeta `tareas`, crea una carpeta nueva llamada `templates`.
2. Dentro de `templates`, crea otra carpeta llamada `tareas`.
3. Dentro de esa segunda carpeta, crea un archivo llamado `index.html` y escribe:
   ```html
   <!DOCTYPE html>
   <html lang="es">
   <head>
       <meta charset="UTF-8">
       <title>Mi Agenda Escolar</title>
       <style>
           body { font-family: Arial, sans-serif; margin: 40px; background-color: #f4f6f9; }
           h1 { color: #2c3e50; }
           .tarjeta { background: white; padding: 15px; margin-bottom: 10px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
       </style>
   </head>
   <body>
       <h1>📚 Mis Tareas Pendientes</h1>

       {% for tarea in tareas %}
           <div class="tarjeta">
               <h3>{{ tarea.materia }}</h3>
               <p>{{ tarea.descripcion }}</p>
           </div>
       {% empty %}
           <p>¡Felicidades! No tienes tareas registradas todavía.</p>
       {% endfor %}
   </body>
   </html>
   ```

---

### Pilar 4: Las URLs (`escuela/urls.py`)
*Aquí creamos el enlace web para que el navegador sepa qué vista abrir.*

1. Abre el archivo `escuela/urls.py` y déjalo así:
   ```python
   from django.contrib import admin
   from django.urls import path
   from tareas.views import lista_tareas

   urlpatterns = [
       path('admin/', admin.site.urls),
       path('', lista_tareas, name='inicio'),
   ]
   ```

---

## Fase 4: Cargar datos y probar la página

1. **Habilita el panel de control** abriendo `tareas/admin.py` y escribiendo:
   ```python
   from django.contrib import admin
   from .models import Tarea

   admin.site.register(Tarea)
   ```
2. **Crea tu usuario administrador** en la terminal (te pedirá usuario, correo —puedes dejarlo vacío con Enter— y contraseña —no se verá mientras la escribes—):
   ```bash
   python manage.py createsuperuser
   ```
3. **Enciende el servidor web:**
   ```bash
   python manage.py runserver
   ```
4. **Prueba tu sistema:**
   * Entra en tu navegador a `http://127.0.0.1:8000/admin`, inicia sesión y agrega 3 tareas de distintas materias.
   * Ahora entra a `http://127.0.0.1:8000/` y verás tus tareas publicadas en tu propia aplicación web.

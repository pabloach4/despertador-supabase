# Despertador de Supabase

Supabase pausa los proyectos gratuitos que pasan 7 días sin actividad. Este repositorio solo tiene una tarea
automática (`.github/workflows/despertador.yml`) que, los lunes y los jueves, hace una consulta pequeña a la base de
datos de la app de dietas para que no se pause.

- No guarda ni lee datos de nadie: usa la clave pública de la app, que sin sesión no da acceso a nada.
- Es público porque GitHub no cobra minutos a los repositorios públicos.
- Si un día falla, GitHub avisa por correo. Lo más probable es que el proyecto esté pausado: se reactiva desde el
  panel de Supabase con «Resume project».

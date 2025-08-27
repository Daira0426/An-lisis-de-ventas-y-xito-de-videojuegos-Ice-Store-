# Analisis-de-ventas-y-exito-de-videojuegos-Ice-Store
## Descripción del Proyecto

Este proyecto simula el rol de analista de datos en la tienda online Ice, que vende videojuegos a nivel global.
El objetivo fue identificar patrones de éxito en los videojuegos (plataformas, géneros, reseñas, clasificaciones ESRB) para detectar proyectos prometedores y planificar campañas publicitarias para 2017, utilizando datos históricos hasta 2016.

## 💻 Funcionalidades

* Limpieza y preparación de datos (games.csv), incluyendo manejo de valores ausentes y estandarización de columnas.

* Análisis de tendencias de lanzamientos y ventas por año y plataforma.

* Evaluación del impacto de reseñas de usuarios y críticos en las ventas.

* Estudio de géneros más rentables y menos rentables.

* Análisis regional del mercado (NA, EU, JP) con comparación de plataformas, géneros y clasificaciones ESRB.

* Pruebas de hipótesis estadísticas para validar diferencias entre plataformas y géneros.

## 🔧 Herramientas

- Python
- Pandas
- NumPy
- Matplotlib
- seaborn
- scipy
- stats

## Resultados

1. **Periodo de análisis**  
   - Se trabajó con datos de **2011 a 2016** para capturar las tendencias más recientes.  

2. **Plataformas líderes en ventas (para campaña 2017)**  
   - **PS3, PS4, X360, XOne, PC, PSV, WiiU, 3DS**.  
   - El **PS2** desapareció gradualmente tras 2012, dando paso al PS3.  

3. **Variabilidad de ventas**  
   - **PS4, X360 y XOne** muestran medianas de ventas más altas.  
   - **PSV y WiiU** presentan ventas más bajas.  

4. **Impacto de reseñas en ventas**  
   - **Críticos**: correlación positiva con ventas globales (r = 0.42).  
   - **Usuarios**: correlación débil, poco impacto directo.  

5. **Géneros más rentables**  
   - **Altamente rentables**: Acción, Deportes, Shooter.  
   - **Moderados**: Rol (RPG), Carreras, Misceláneo, Plataforma.  
   - **Bajos**: Lucha, Simulación, Puzzle, Aventura, Estrategia.  

6. **Preferencias regionales**  
   - **NA**: domina X360 y géneros de Acción, Shooter y Deportes.  
   - **EU**: PS3 lidera, con Acción y Deportes como géneros principales.  
   - **JP**: DS y géneros RPG y Plataforma.  

7. **Clasificaciones ESRB**  
   - "E" (Everyone) tiene ventas más altas globalmente.  
   - "M" (Mature) vende bien en NA y EU, menos en JP.  
   - "T" (Teen) mantiene ventas considerables, sobre todo en NA.  

## Conclusiones

- Las **plataformas más prometedoras para 2017** son **PS4, XOne y 3DS**, ya que muestran ventas consistentes o en crecimiento.  
- Las **reseñas de críticos son un factor clave** en el éxito de los videojuegos, más que las reseñas de usuarios.  
- Los géneros más rentables son **Acción, Deportes y Shooter**, mientras que RPG mantiene un nicho fuerte en Japón.  
- Existen **diferencias culturales marcadas** en la preferencia de géneros y plataformas entre NA, EU y JP.  
- La **clasificación ESRB** influye en ventas: los juegos "E" son más universales, mientras que los "M" concentran más ventas en mercados occidentales.  
- **Pruebas de hipótesis**:  
  - Xbox One y PC tienen calificaciones promedio de usuarios **diferentes** (p = 0.000107).  
  - Los géneros Acción y Deportes tienen calificaciones promedio **iguales** (p = 0.841).  

# Pronts para la ia utilizados en la Prueba tecnica.

## Pront N°1

Utilice ChatGpt para la generacion de la estruptura html del carrucel, tome lo que chat me dio y los cambie y adapte segun los que necesitaba, este es el pronto utilizado para ello:

*ayudame con el codigo html de un carrusel para testimonials, con semantica:  Testimonios (#testimonials · etiqueta "Testimonios")
Título: "Lo que dicen nuestros clientes"
• Amelia Ortiz, Gerente general — "Encontraron en una semana problemas que
llevábamos meses sin ver. El reporte fue clarísimo."
• Jacobo Restrepo, CTO — "Su revisión nos ayudó a lanzar la nueva versión sin incidentes.
Ahora auditamos cada trimestre."
• Mariana Quintero, Líder de producto — "Por fin un reporte técnico que todo el equipo
entiende. Las prioridades quedaron claras desde el día uno."*

Respuesta:
```<section id="testimonials" aria-labelledby="testimonials-title">

    <header class="testimonials-header">
        <span class="section-label">Testimonios</span>
        <h2 id="testimonials-title">Lo que dicen nuestros clientes</h2>
    </header>

    <div class="testimonials-carousel">

        <!-- Testimonio 1 -->
        <figure class="testimonial-card">
            <blockquote>
                <p>
                    “Encontraron en una semana problemas que llevábamos
                    meses sin ver. El reporte fue clarísimo.”
                </p>
            </blockquote>

            <figcaption>
                <strong>Amelia Ortiz</strong>
                <span>Gerente general</span>
            </figcaption>
        </figure>

        <!-- Testimonio 2 -->
        <figure class="testimonial-card">
            <blockquote>
                <p>
                    “Su revisión nos ayudó a lanzar la nueva versión
                    sin incidentes. Ahora auditamos cada trimestre.”
                </p>
            </blockquote>

            <figcaption>
                <strong>Jacobo Restrepo</strong>
                <span>CTO</span>
            </figcaption>
        </figure>

        <!-- Testimonio 3 -->
        <figure class="testimonial-card">
            <blockquote>
                <p>
                    “Por fin un reporte técnico que todo el equipo
                    entiende. Las prioridades quedaron claras
                    desde el día uno.”
                </p>
            </blockquote>

            <figcaption>
                <strong>Mariana Quintero</strong>
                <span>Líder de producto</span>
            </figcaption>
        </figure>

    </div>

    <!-- Controles del carrusel -->
    <div class="carousel-controls">
        <button type="button" class="prev" aria-label="Testimonio anterior">
            &#10094;
        </button>

        <button type="button" class="next" aria-label="Siguiente testimonio">
            &#10095;
        </button>
    </div>
</section>```



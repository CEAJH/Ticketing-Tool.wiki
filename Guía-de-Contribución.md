# 🤝 Guía de Contribución – Ticketing-Tool

Gracias por tu interés en contribuir al proyecto **Ticketing-Tool**.  
Este documento describe el proceso, reglas y mejores prácticas para colaborar de manera eficiente.

---

# 📌 1. Requisitos Previos

Antes de empezar, asegúrate de tener instalado:

- Git (última versión)
- PHP 7.4+
- MySQL 5.7+
- Servidor local: XAMPP / WAMP / MAMP
- Editor recomendado: VSCode o PHPStorm

También revisa:

- README.md
- Wiki del proyecto
- Arquitectura del sistema

---

# 🌿 2. Convenciones de Ramas (Branching Model)

Usamos el siguiente modelo:

| Rama | Descripción |
|------|-------------|
| `main` | Código estable y listo para producción. |
| `develop` | Integración de nuevas funciones antes de pasar a producción. |
| `feature/nombre` | Desarrollo de nuevas funcionalidades. |
| `fix/nombre` | Correcciones de errores. |

📌 **Regla clave:** Nunca hagas commits directamente a `main`.

---

# 🧩 3. Cómo Contribuir Paso a Paso

## 🔹 3.1 Clonar el repositorio

```bash
git clone https://github.com/CEAJH/Ticketing-Tool.git
cd Ticketing-Tool

<h2 data-start="1348" data-end="1379">3.2 Crear un nuevo branch</h2>
<p data-start="1381" data-end="1403">Para nuevas funciones:</p>
<pre class="overflow-visible!" data-start="1405" data-end="1460"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git checkout -b feature/nueva-funcionalidad
</span></span></code></div></div></pre>
<p data-start="1462" data-end="1480">Para correcciones:</p>
<pre class="overflow-visible!" data-start="1482" data-end="1524"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git checkout -b fix/correccion
</span></span></code></div></div></pre>
<hr data-start="1526" data-end="1529">
<h2 data-start="1531" data-end="1570">🔹 3.3 Realizar cambios en el código</h2>
<ul data-start="1572" data-end="1697">
<li data-start="1572" data-end="1619">
<p data-start="1574" data-end="1619">Mantén el orden y la estructura del proyecto.</p>
</li>
<li data-start="1620" data-end="1653">
<p data-start="1622" data-end="1653">Sigue los estándares de estilo.</p>
</li>
<li data-start="1654" data-end="1697">
<p data-start="1656" data-end="1697">Prueba tus cambios antes de hacer commit.</p>
</li>
</ul>
<hr data-start="1699" data-end="1702">
<h2 data-start="1704" data-end="1729">🔹 3.4 Agregar cambios</h2>
<pre class="overflow-visible!" data-start="1731" data-end="1752"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git add .
</span></span></code></div></div></pre>
<hr data-start="1754" data-end="1757">
<h2 data-start="1759" data-end="1809">🔹 3.5 Hacer commits con mensajes profesionales</h2>
<p data-start="1811" data-end="1831">Formato recomendado:</p>
<pre class="overflow-visible!" data-start="1833" data-end="1864"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">tipo: descripción breve</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1866" data-end="1883">Tipos permitidos:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Tipo | Uso
-- | --
feat | Nueva funcionalidad
fix | Correcciones
docs | Documentación
refactor | Reestructuración
style | Formato (identación, espacios)
test | Pruebas

</div></div>
<p data-start="2089" data-end="2098">Ejemplos:</p>
<pre class="overflow-visible!" data-start="2100" data-end="2267"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git commit -m </span><span><span class="hljs-string">"feat: agregar módulo de clientes"</span></span><span>
git commit -m </span><span><span class="hljs-string">"fix: corregir error en conexión MySQL"</span></span><span>
git commit -m </span><span><span class="hljs-string">"docs: actualizar guía de instalación"</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2269" data-end="2272">
<h2 data-start="2274" data-end="2312">🔹 3.6 Subir cambios al repositorio</h2>
<pre class="overflow-visible!" data-start="2314" data-end="2369"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git push origin feature/nueva-funcionalidad
</span></span></code></div></div></pre>
<hr data-start="2371" data-end="2374">
<h1 data-start="2376" data-end="2410">📬 4. Crear un Pull Request (PR)</h1>
<ol data-start="2412" data-end="2498">
<li data-start="2412" data-end="2448">
<p data-start="2415" data-end="2448">Ir a GitHub → <strong data-start="2429" data-end="2446">Pull Requests</strong></p>
</li>
<li data-start="2449" data-end="2482">
<p data-start="2452" data-end="2482">Clic en <strong data-start="2460" data-end="2480">New Pull Request</strong></p>
</li>
<li data-start="2483" data-end="2498">
<p data-start="2486" data-end="2498">Seleccionar:</p>
</li>
</ol>
<pre class="overflow-visible!" data-start="2500" data-end="2547"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">from: tu rama (feature/...)</span></span><span>
</span><span><span class="hljs-section">to: develop</span></span><span>
</span></span></code></div></div></pre>
<ol start="4" data-start="2549" data-end="2576">
<li data-start="2549" data-end="2576">
<p data-start="2552" data-end="2576">Escribe un título claro:</p>
</li>
</ol>
<pre class="overflow-visible!" data-start="2578" data-end="2621"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">feat: nuevo formulario para tickets</span></span><span>
</span></span></code></div></div></pre>
<ol start="5" data-start="2623" data-end="2650">
<li data-start="2623" data-end="2650">
<p data-start="2626" data-end="2650">Incluye una descripción:</p>
</li>
</ol>
<ul data-start="2652" data-end="2733">
<li data-start="2652" data-end="2667">
<p data-start="2654" data-end="2667">Qué se hizo</p>
</li>
<li data-start="2668" data-end="2679">
<p data-start="2670" data-end="2679">Por qué</p>
</li>
<li data-start="2680" data-end="2715">
<p data-start="2682" data-end="2715">Evidencias (capturas si aplica)</p>
</li>
<li data-start="2716" data-end="2733">
<p data-start="2718" data-end="2733">Cómo probarlo</p>
</li>
</ul>
<ol start="6" data-start="2735" data-end="2748">
<li data-start="2735" data-end="2748">
<p data-start="2738" data-end="2748">Enviar PR.</p>
</li>
</ol>
<hr data-start="2750" data-end="2753">
<h1 data-start="2755" data-end="2783">🕵️‍♂️ 5. Revisión y Merge</h1>
<p data-start="2785" data-end="2811">El administrador revisará:</p>
<ul data-start="2813" data-end="2909">
<li data-start="2813" data-end="2834">
<p data-start="2815" data-end="2834">Estilo del código</p>
</li>
<li data-start="2835" data-end="2853">
<p data-start="2837" data-end="2853">Funcionamiento</p>
</li>
<li data-start="2854" data-end="2880">
<p data-start="2856" data-end="2880">Que no se rompa la app</p>
</li>
<li data-start="2881" data-end="2909">
<p data-start="2883" data-end="2909">Que siga la arquitectura</p>
</li>
</ul>
<p data-start="2911" data-end="2925">Si se aprueba:</p>
<ul data-start="2927" data-end="3001">
<li data-start="2927" data-end="2956">
<p data-start="2929" data-end="2956">Se hace merge a <strong data-start="2945" data-end="2956">develop</strong></p>
</li>
<li data-start="2957" data-end="3001">
<p data-start="2959" data-end="3001">En la siguiente release se pasa a <strong data-start="2993" data-end="3001">main</strong></p>
</li>
</ul>
<p data-start="3003" data-end="3023">Si requiere cambios:</p>
<ul data-start="3025" data-end="3058">
<li data-start="3025" data-end="3058">
<p data-start="3027" data-end="3058">Se solicitarán ajustes en el PR</p>
</li>
</ul>
<hr data-start="3060" data-end="3063">
<h1 data-start="3065" data-end="3119">🧹 6. Limpieza de ramas (opcional después del merge)</h1>
<pre class="overflow-visible!" data-start="3121" data-end="3174"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git branch -d feature/nueva-funcionalidad
</span></span></code></div></div></pre>
<hr data-start="3176" data-end="3179">
<h1 data-start="3181" data-end="3209">📝 7. Estándares de Código</h1>
<h2 data-start="3211" data-end="3222">Para PHP</h2>
<ul data-start="3223" data-end="3410">
<li data-start="3223" data-end="3266">
<p data-start="3225" data-end="3266">Usar camelCase en variables y funciones</p>
</li>
<li data-start="3267" data-end="3295">
<p data-start="3269" data-end="3295">Identación de 4 espacios</p>
</li>
<li data-start="3296" data-end="3322">
<p data-start="3298" data-end="3322">Evitar duplicar código</p>
</li>
<li data-start="3323" data-end="3376">
<p data-start="3325" data-end="3376">No dejar debug (<code data-start="3341" data-end="3351">var_dump</code>, <code data-start="3353" data-end="3359">echo</code>) en producción</p>
</li>
<li data-start="3377" data-end="3410">
<p data-start="3379" data-end="3410">Crear funciones reutilizables</p>
</li>
</ul>
<h2 data-start="3412" data-end="3428">Para HTML/CSS</h2>
<ul data-start="3429" data-end="3516">
<li data-start="3429" data-end="3456">
<p data-start="3431" data-end="3456">Etiquetas en minúsculas</p>
</li>
<li data-start="3457" data-end="3482">
<p data-start="3459" data-end="3482">Evitar estilos inline</p>
</li>
<li data-start="3483" data-end="3516">
<p data-start="3485" data-end="3516">Mantener archivos organizados</p>
</li>
</ul>
<hr data-start="3518" data-end="3521">
<h1 data-start="3523" data-end="3574">🧪 8. Pruebas que deben realizarse antes de un PR</h1>
<ul data-start="3576" data-end="3812">
<li data-start="3576" data-end="3602">
<p data-start="3578" data-end="3602">Crear cliente funciona</p>
</li>
<li data-start="3603" data-end="3628">
<p data-start="3605" data-end="3628">Crear ticket funciona</p>
</li>
<li data-start="3629" data-end="3660">
<p data-start="3631" data-end="3660">Listado de tickets funciona</p>
</li>
<li data-start="3661" data-end="3690">
<p data-start="3663" data-end="3690">No hay errores en consola</p>
</li>
<li data-start="3691" data-end="3717">
<p data-start="3693" data-end="3717">No hay warnings de PHP</p>
</li>
<li data-start="3718" data-end="3744">
<p data-start="3720" data-end="3744">Conexión MySQL estable</p>
</li>
<li data-start="3745" data-end="3772">
<p data-start="3747" data-end="3772">CSS carga correctamente</p>
</li>
<li data-start="3773" data-end="3812">
<p data-start="3775" data-end="3812">No rompe funcionalidades existentes</p>
</li>
</ul>
<hr data-start="3814" data-end="3817">
<h1 data-start="3819" data-end="3853">🙋 9. Preguntas Frecuentes (FAQ)</h1>
<h3 data-start="3855" data-end="3901">❓ ¿Puedo trabajar directamente en develop?</h3>
<p data-start="3902" data-end="3934">No. Siempre usa un branch nuevo.</p>
<h3 data-start="3936" data-end="3971">❓ ¿Puedo enviar cambios sin PR?</h3>
<p data-start="3972" data-end="4013">No. Todos los cambios deben pasar por PR.</p>
<h3 data-start="4015" data-end="4054">❓ ¿Qué pasa si mi PR tiene errores?</h3>
<p data-start="4055" data-end="4092">El administrador pedirá correcciones.</p>
<hr data-start="4094" data-end="4097">
<h1 data-start="4099" data-end="4141">🏁 10. Resumen del flujo de contribución</h1>
<pre class="overflow-visible!" data-start="4143" data-end="4382"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-bullet">1.</span></span><span> git clone
</span><span><span class="hljs-bullet">2.</span></span><span> git checkout -b feature/nueva-funcion
</span><span><span class="hljs-bullet">3.</span></span><span> Editar código
</span><span><span class="hljs-bullet">4.</span></span><span> git add .
</span><span><span class="hljs-bullet">5.</span></span><span> git commit -m "feat: descripción clara"
</span><span><span class="hljs-bullet">6.</span></span><span> git push origin feature/nueva-funcion
</span><span><span class="hljs-bullet">7.</span></span><span> Crear Pull Request hacia develop
</span><span><span class="hljs-bullet">8.</span></span><span> Esperar revisión y merge</span></span></code></div></div></pre>
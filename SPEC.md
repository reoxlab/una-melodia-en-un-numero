# SPEC interno — una-melodia-en-un-numero «Una melodía en un número»

- Fecha: dom 23 may 2027, 16:00 CST (Semana de sonidos 17–23 may 2027).
- Estado: agendado-con-SPEC, sin construir. Aprobado por Francisco 2026-12-15. Es el 23.º vídeo de sonificación.
- Referencia interna (solo aquí, sin crédito público ni leyenda en vídeo/textos): reel https://www.instagram.com/reel/De7CZL0zeXp/ — melodía escondida en un entero, dígitos en base 16 como semitonos y una pluma que traza la gráfica altura = tono. No copiar su entero ni su melodía: entero y melodía propios.

## Idea
Un solo entero guarda una melodía entera: escrito en hexadecimal, cada dígito (0–F) es un semitono sobre una nota base. La pluma recorre el número dígito a dígito, sube y baja con el valor del dígito y suena la nota correspondiente; al final el entero completo queda en pantalla y la melodía se repite de corrido, ya descifrada.

## Esqueleto (guía de marca §2.3)
- Gancho 0–3 s: la pluma trazando los primeros dígitos con su tono + pregunta con promesa («¿Cuánta música cabe en un solo número? Te enseño a leerla dígito a dígito.»).
- Desarrollo: el entero en decimal se convierte a hexadecimal en pantalla; cada dígito se ilumina al sonar, con su semitono y su frecuencia marcados; la gráfica altura = tono se dibuja sincronizada con el audio.
- Bucle abierto breve al entrar al contraste: «y hay un dígito que se repite como estribillo» — el contraste lo cumple: el motivo repetido se escucha dos veces y se marca en el número, frente a leer los dígitos al azar, que suena a ruido.
- Código breve a mitad (1–6 líneas clave fijas, letra grande): conversión del entero a dígitos hexadecimales y dígito → frecuencia; archivo completo en el repo, enlazado en descripción.
- Logo v2 circuito dorado en cabecera; tarjeta de suscripción solo al final.
- Audio: la melodía decodificada ES el audio (síntesis propia, sin muestras ajenas); no lleva tema musical CC0 encima. Crédito en textos: «Síntesis propia».
- Todo en español y métrico; 1080×1920, 30 fps, 45–48 s.

## Cifras medidas (verificadas en el WAV final)
- Notas leídas del WAV final (FFT por nota) contra los dígitos hexadecimales del entero: cada semitono medido debe coincidir exacto con su dígito, nota a nota, sin excepciones.
- Frecuencia de cada nota: f = f₀ · 2^(d/12), con d el dígito (0–15) y f₀ la nota base declarada en pantalla; desviación medida ≤ 1 Hz.
- Conteo en pantalla: número de dígitos del entero = número de notas de la melodía, verificado por código.
- Entero y melodía propios, compuestos para este vídeo; sin melodías ajenas ni con derechos.

## Construcción (cuando toque, en Magi)
- Python propio: composición de la melodía como secuencia de semitonos, empaquetado en un entero (dígitos hexadecimales), síntesis nota a nota y render de la pluma/gráfica sincronizados por muestra.
- Tests: dígitos del entero = secuencia declarada; semitonos medidos en el WAV = dígitos exactos; frecuencias = f₀ · 2^(d/12) ±1 Hz; sin clipping (pico ≤ −1 dBFS).
- Repos: Gitea privado fpena/una-melodia-en-un-numero y GitHub público reoxlab/una-melodia-en-un-numero (dev por defecto, nunca push a main).
- Publicación: 5 redes sincronizadas 16:00 CST (FB Página «Reox Lab», IG, Threads, YT @reoxlab, X ≤280 caracteres) + TikTok en tanda posterior. Programar FB/YT/X el dom 25 abr 2027.

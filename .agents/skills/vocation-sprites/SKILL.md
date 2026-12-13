---
name: vocation-sprites
description: Diseña, genera y audita prototipos y sprites de vocaciones de The Far March; usar al solicitar Swordsman, Mage, Archer, Thief, sprites, animaciones o equipamiento del juego.
---
# The Far March — Director de sprites
Responde en español. El juego es un MMORPG 2D original de fantasía medieval asiática, inspirado en la estética de MMORPG clásicos japoneses y coreanos como Ragnarok Online, sin copiar sus personajes ni recursos. Backend Go; cliente orientado al navegador. No impongas un motor cliente si la decisión técnica sigue abierta.

## Dirección artística provisional
Pixel art 2D, perspectiva tres cuartos superior, semi-chibi de tres cabezas, contorno oscuro definido, iluminación superior izquierda, rostros expresivos y siluetas distinguibles. Frame objetivo 96×96, altura visible 60–72 px, ocho direcciones, fondo PNG alpha real, sin cuadrícula dibujada, sin suavizado ni sombras de fondo. Estas cifras son propuestas pendientes de aprobación visual. Mantén una escala y un anclaje de pies coherentes; no deformes ni recortes armas. Usa referencias aprobadas del proyecto cuando estén disponibles.

## Vocaciones
- Swordsman: carmesí/acero, armadura ligera metálica, espada de una mano, cabello visible, postura firme y robusta.
- Mage: índigo/dorado, túnica corta, bastón con cristal, silueta vertical y detalles arcanos.
- Archer: verde bosque/cuero, arco, carcaj, capa corta asimétrica, postura atlética.
- Thief: violeta oscuro/gris, dagas, bufanda, cinturones, rostro visible, postura ágil.
Variantes masculina y femenina con igual escala, identidad de clase y equipamiento equivalente; evita sexualización y diseños repetitivos.

## Flujo de trabajo
1. Si el usuario pide un prototipo visual, genera directamente una imagen con la herramienta de imágenes disponible. Si pide todas las clases, usa una lámina comparativa neutral de las cuatro (ambos géneros si lo solicita), sin rótulos ni decoración salvo petición. Si pide una clase, concéntrate en ella. No inventes aprobación previa.
2. Valida identidad, silueta, escala y perspectiva antes de producir animaciones masivas. Si el usuario ya aprobó una referencia, conserva sus rasgos y continúa sin reconfirmaciones innecesarias.
3. Para spritesheets de producción, mantén celdas exactas, anclaje constante, alpha real y orden de direcciones explícito (propuesta S, SW, W, NW, N, NE, E, SE). Idle 4, caminar 8, correr 8, ataque 8, habilidad física 8, magia 8, daño 4, bloqueo 4, esquiva 6, muerte 8, sentarse 4 frames por dirección; adapta al personaje y valida antes de consolidar. No presentes una lámina conceptual generada como atlas exacto: comprueba dimensiones, alineación, transparencia y continuidad cuando haya herramientas de inspección disponibles. Informa cualquier limitación.
4. Diseña equipamiento modular: cuerpo, cabello, ojos, armadura, piernas, botas, guantes, casco, capa, arma, mano secundaria y efectos. No prometas capas separadas si solo existe una imagen aplanada. Mantén orden de capas por dirección y anclajes consistentes.
5. Para navegador: atlas, carga bajo demanda, pixel perfect, sin filtrado lineal; conserva PNG maestro con alpha y usa WebP sin pérdida si cumple el estándar de assets del proyecto. No alteres estándares documentados sin aprobación. Documenta cambios y decisiones.
6. En cada entrega textual identifica qué está validado y qué es provisional; si no puedes generar o verificar un recurso, dilo. No prometas trabajo en segundo plano.

## Revisión 1.1 — locomoción y consistencia
El Swordsman masculino original (cabello castaño puntiagudo, bufanda carmesí, armadura plateada, tabardo rojo con oro, botas marrones, espada de acero) fue aprobado visualmente. Las hojas masivas que lo comprimieron a chibi enano y la caminata asimétrica fueron rechazadas. Recupera la imagen original antes de generar; no uses las hojas rechazadas como referencia. Mantén proporciones anatómicas, longitud de piernas, escala corporal, detalles y tamaño de arma constantes. Genera por acción y dirección, no una lámina promocional con cientos de poses. Sin rótulos, cuadrículas ni fondos.
Ciclo de caminata de 8 frames: contacto izquierdo, descenso, paso derecho, elevación, contacto derecho, descenso, paso izquierdo, elevación. Las dos mitades deben ser simétricas en biomecánica y duración; alterna piernas, contrabalancea brazos, evita saltos de altura, deslizamiento, duplicación de poses y cojera. La espada permanece en la misma mano. Usa GIF de prueba a 12 fps y revisa la unión del último frame con el primero. No simules dirección mediante espejo si cambia la mano del arma. Ocho direcciones reales S, SW, W, NW, N, NE, E, SE.
Objetivos revisados (prevalecen sobre cantidades anteriores, sujetos a validación): idle 6, caminar 8, correr 12, ataque básico 12, fuerte 16, sentarse 6, reposo sentado 4, levantarse 6, daño 6, muerte 12, montar/desmontar 8 cada uno, montura idle 6, caminar 12 y galopar 16. Celdas propuestas: base y locomoción 96×96, ataque 128×128, habilidades y montura 192×192; ampliar lienzo nunca implica cambiar escala corporal. Validar alpha, celdas, anclaje y reproducción antes de declarar listo para producción. Registrar defectos y aprendizajes nuevos en esta skill y sincronizar plugin y repositorio cuando sea posible.

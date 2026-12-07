# Simulador de movimiento

Simulador 3D del movimiento de un cuerpo (HTML + JavaScript + Three.js).

## Variables
Masa (m), velocidad inicial (v0), aceleración (a), fuerza aplicada (F), gravedad (g), tiempo (t) y altura inicial (h0).

## Fórmulas
- a_neta = a + F/m - g
- v = v0 + a_neta * t
- y = h0 + v0 * t + 1/2 * a_neta * t^2
- P = m * g
- F_neta = m * a_neta

## Uso
Abrir `index.html` en el navegador (requiere internet para cargar Three.js).

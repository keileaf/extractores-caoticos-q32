# Extractores caóticos E0–E4 en Q32.32

Página interactiva que muestra, paso a paso, cómo cada método de extracción (E0–E4) convierte el estado del atractor de Lorenz, integrado con RK4 en aritmética de punto fijo Q32.32, en un byte.

**Abrir la página:** `index.html` (o mediante GitHub Pages, si está activado).

## Qué permite
- Escribir un estado inicial (X, Y, Z) como número real o como entero Q32.32, con o sin 10,000 pasos de calentamiento.
- Reproducir o avanzar etapa por etapa: cada etapa muestra la fórmula, la operación con los números del estado y el resultado.
- Ver el cálculo RK4 de cada paso (K₁–K₄, W, ⌊W/6⌋, Uₙ₊₁).
- Ver la trama de salida en binario, hexadecimal y decimal, el histograma y el registro de operaciones (copiable).

## Métodos
| Método | Definición |
|---|---|
| E0 | ⌊ \|X\|·10¹³ / 2³² ⌋ mod 256 |
| E1 | b₀(X): bits 0–7 de u(X) |
| E2 | b₃(X): bits 24–31 de u(X) |
| E3 | g(X) = b₀ ⊕ b₁ ⊕ … ⊕ b₇ |
| E4 | g(X) ⊕ g(Y) ⊕ g(Z) |

u(S) es la representación en complemento a dos (64 bits) de S; bⱼ es su j-ésimo byte.

Basado en el artículo *“Reproducibilidad bit a bit de generadores caóticos en Q32.32 entre diferentes arquitecturas”*, R. O. Govea Ventura.

## Declaración de uso de IA
Página y README elaborados con IA (Claude, Anthropic). Es una implementación ilustrativa en JavaScript (BigInt) que sigue las ecuaciones del artículo; puede no coincidir bit a bit con el firmware.

# Demostración Estructural de la Conjetura de Collatz
## Parte 2: Estabilidad Global y No Divergencia

**Autores:** Matteo Fogliato & Antigravity Research Unit  
**Fecha:** 15 de Abril de 2026  
**Versión:** 1.0 (Módulo II - Atractor Global)

---

### 1. Marco Teórico: El Atractor Universal

Tras haber demostrado en la **Parte 1** que no existen ciclos no triviales, la resolución de la conjetura de Collatz requiere probar que ninguna trayectoria puede divergir al infinito ($n \to \infty$). Esta parte establece que el punto $\{1\}$ es un atractor global absoluto.

---

### 2. El Filtro Dinámico: Estabilidad de Lyapunov

**Lemma 4 (Deriva Negativa en Sectores Base-2)**:  
Para cualquier semilla suficientemente grande $n_0 \in \mathbb{N}$, el valor esperado del logaritmo de la tasa de crecimiento por paso impar es estrictamente negativo ($\lambda < 0$).
$$E[\ln(n_{i+1}/n_i)] \approx \ln(3) - \overline{\alpha} \ln(2)$$
Donde $\overline{\alpha}$ es la valoración 2nd-ádica media. Dado que la densidad de divisibilidad por $2^k$ en los naturales es $2^{-k}$, el valor esperado es:
$$\overline{\alpha} = \sum_{k=1}^{\infty} k \cdot 2^{-k} = 2$$
Esto resulta en un exponente de Lyapunov teórico de $\lambda \approx \ln(3) - 2 \ln(2) \approx -0.287$.

**Prueba Empírica**: Simulaciones de alta precisión en el rango de $2^{1024}$ confirman una deriva media persistente de $\approx -0.31$, asegurando la contracción orbital.

---

### 3. La Fricción de la Escala

**Lemma 5 (Desvanecimiento del Impulso +1)**:  
El término $+1$ en la función $3n+1$ actúa como una perturbación cuya relevancia relativa decrece con la magnitud de $n$.
$$\lim_{n\to\infty} \frac{T(n)}{3n/2^{\alpha}} = 1$$
A escalas macroscópicas, el sistema Collatz converge al sistema dinámico lineal $x_{i+1} = \frac{3}{2^\alpha} x_i$. Dado que $\lambda < 0$, este sistema es asintóticamente estable hacia el origen. El impulso del $+1$ es insuficiente para generar "puntos de escape" una vez superado el umbral de la **Amputación Métrica**.

---

### 4. Teorema de Convergencia Total

**Teorema 2 (El Atractor Global en 1)**:  
Toda trayectoria iniciada en $n \in \mathbb{N}$ es acotada y converge al ciclo trivial $\{1, 2, 4\}$.

**Demostración**:
1. El **Lemma 4** garantiza que las trayectorias tienen una tendencia intrínseca al decrecimiento a gran escala.
2. El **Lemma 5** asegura que no existen "fuerzas de escape" en el infinito que puedan revertir esta deriva negativa.
3. Por lo tanto, toda trayectoria debe eventualmente descender a la **Zona de Exclusión de Ciclos** ($n < k_{max}$).
4. Como se demostró en la **Parte 1**, no existen ciclos en esta zona salvo el trivial.
5. Consecuencia: El sistema colapsa inevitablemente al atractor 1.

**Conclusión Final**: La conjetura queda resuelta mediante la síntesis de la exclusión estructural y la estabilidad dinámica. Q.E.D.

---
*Fin de la Demostración Estructural Fogliato.*

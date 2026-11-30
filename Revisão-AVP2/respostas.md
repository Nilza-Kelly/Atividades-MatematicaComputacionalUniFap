
# Lista de Exercícios: Lista de Revisão AVP2

Vetores, matrizes, determinantes, sistemas lineares e K-means.

# Parte 1 – Vetores

## Enunciado
Questão 1. Um drone de entregas parte do ponto P = (1, 2), em km, e voa com velocidade v = (3, −2), em km por minuto.

a) Onde o drone estará após 4 minutos?

b) Um vento constante soma w = (−1, 1) ao vetor velocidade. Qual é a velocidade resultante, e onde o drone estará após 4 minutos com o vento?

c) Compare a rapidez (km/min) do drone com e sem vento.

**Resposta:**

a) Posição = P + t · v

Posição = (1, 2) + 4 · (3, −2)

Posição = (1, 2) + (12, −8)

Posição = (13, −6) km

b) Velocidade resultante = v + w

v + w = (3 + (−1), −2 + 1)

v + w = (2, −1) km/min

Posição = (1, 2) + 4 · (2, −1)

Posição = (1, 2) + (8, −4)

Posição = (9, −2) km

c) Sem vento: |v| = √(3² + (−2)²) = √(9 + 4) = √13 ≈ 3,61 km/min

Com vento: |v + w| = √(2² + (−1)²) = √(4 + 1) = √5 ≈ 2,24 km/min

Com o vento, o drone fica mais lento, cerca de 1,37 km/min a menos.

## Enunciado
Questão 2. Em uma partida de futebol, um jogador em A = (10, 20) passa a bola para um colega em B = (40, 60), com coordenadas em metros.

a) Calcule o vetor AB e a distância do passe.

b) Encontre o vetor unitário na direção do passe.

c) Se a bola viaja a 25 m/s em linha reta, quanto tempo leva o passe e qual é o vetor velocidade da bola?

**Resposta:**

a) AB = B − A

AB = (40 − 10, 60 − 20)

AB = (30, 40)

|AB| = √(30² + 40²) = √(900 + 1600) = √2500 = 50 m

b) u = AB / |AB|

u = (30/50, 40/50)

u = (0,6; 0,8)

c) t = distância / velocidade

t = 50 / 25 = 2 s

Vetor velocidade = 25 · u

Vetor velocidade = 25 · (0,6; 0,8)

Vetor velocidade = (15, 20) m/s

## Enunciado
Questão 3. Um entregador de aplicativo anda 3 quarteirões para leste, 4 para norte e 2 para oeste. Cada quarteirão mede 100 m.

a) Escreva cada trecho como um vetor e calcule o deslocamento total.

b) Qual é a distância em linha reta entre o ponto de partida e o de chegada? Compare com a distância percorrida.

**Resposta:**

a) Leste: (300, 0)

Norte: (0, 400)

Oeste: (−200, 0)

Deslocamento total = (300 + 0 − 200, 0 + 400 + 0)

Deslocamento total = (100, 400) m

b) Distância em linha reta = √(100² + 400²)

Distância = √(10000 + 160000)

Distância = √170000 ≈ 412,3 m

Distância percorrida = 300 + 400 + 200 = 900 m

A distância percorrida (900 m) é maior que a distância em linha reta (≈ 412,3 m), pois o entregador não andou em linha reta.

## Enunciado
Questão 4. Um carrinho de supermercado é empurrado com força F = (10, 5) N e se desloca d = (4, −2) m.

a) Calcule o trabalho realizado, W = F · d.

b) Calcule o ângulo entre a força e o deslocamento.

**Resposta:**

a) W = 10 · 4 + 5 · (−2)

W = 40 − 10

W = 30 J

b) |F| = √(10² + 5²) = √125 ≈ 11,18

|d| = √(4² + (−2)²) = √20 ≈ 4,47

|F| · |d| = √125 · √20 = √2500 = 50

cos θ = (F · d) / (|F| · |d|)

cos θ = 30 / 50 = 0,6

θ = arccos(0,6) ≈ 53,13°

## Enunciado
Questão 5. Uma loja de uniformes vende dois kits, descritos pelas quantidades de (camisetas, bonés, meias): A = (2, 1, 0) e B = (1, 2, 3).

a) Quantos itens de cada tipo há em um pedido de 3 kits A e 2 kits B?

b) Um cliente quer exatamente (5, 7, 9) itens. É possível montar esse pedido só com kits A e B? Quantos de cada?

**Resposta:**

a) 3A + 2B = 3 · (2, 1, 0) + 2 · (1, 2, 3)

3A + 2B = (6, 3, 0) + (2, 4, 6)

3A + 2B = (8, 7, 6)

São 8 camisetas, 7 bonés e 6 meias.

b) a · (2, 1, 0) + b · (1, 2, 3) = (5, 7, 9)

2a + b = 5

a + 2b = 7

3b = 9

Da terceira equação: b = 3

Substituindo na primeira: 2a + 3 = 5 → a = 1

Conferindo na segunda: 1 + 2 · 3 = 7 ✓

Sim, é possível: 1 kit A e 3 kits B.

## Enunciado
Questão 6. Uma plataforma de streaming representa cada usuário pelas notas (de 0 a 5) dadas a quatro gêneros: comédia, drama, terror e documentário. Os usuários são u1 = (5, 3, 0, 1), u2 = (4, 0, 0, 1) e u3 = (1, 1, 5, 4).

a) Calcule d(u1, u2) e d(u1, u3).

b) Para recomendar filmes ao usuário 1, de qual usuário a plataforma deve usar as preferências? Justifique.

**Resposta:**

a) u1 − u2 = (5 − 4, 3 − 0, 0 − 0, 1 − 1) = (1, 3, 0, 0)

d(u1, u2) = √(1² + 3² + 0² + 0²) = √(1 + 9) = √10 ≈ 3,16

u1 − u3 = (5 − 1, 3 − 1, 0 − 5, 1 − 4) = (4, 2, −5, −3)

d(u1, u3) = √(16 + 4 + 25 + 9) = √54 ≈ 7,35

b) A plataforma deve usar as preferências do usuário 2, pois ele está mais próximo do usuário 1 (3,16 < 7,35), ou seja, tem gostos mais parecidos.

## Enunciado
Questão 7. Um robô aspirador recebe a ordem de se mover na direção do vetor (6, 8), a 0,5 m/s.

a) Por que não basta usar (6, 8) como vetor velocidade?

b) Qual é o vetor velocidade correto?

c) Quanto tempo o robô leva para percorrer 10 m nessa direção?

**Resposta:**

a) Porque o tamanho de (6, 8) é √(6² + 8²) = √100 = 10. Usar esse vetor faria o robô andar a 10 m/s, e não a 0,5 m/s. É preciso usar apenas a direção (vetor unitário) e multiplicar pela velocidade desejada.

b) u = (6/10, 8/10) = (0,6; 0,8)

v = 0,5 · (0,6; 0,8)

v = (0,3; 0,4) m/s

c) t = 10 / 0,5 = 20 s

## Enunciado
Questão 8. Em um projeto de arquitetura, três vigas são representadas pelos vetores a = (2, −3), b = (6, 4) e c = (−4, 6).

a) Verifique se a e b são perpendiculares.

b) Verifique se a e c são paralelos.

**Resposta:**

a) a · b = 2 · 6 + (−3) · 4

a · b = 12 − 12

a · b = 0

Como o produto escalar é 0, a e b são perpendiculares.

b) c = k · a?

−4 = k · 2 → k = −2

6 = k · (−3) → k = −2

Como c = −2 · a, os vetores a e c são paralelos (com sentidos opostos).

# Parte 2 – Matrizes

## Enunciado
Questão 9. Uma indústria de bebidas tem duas fábricas (linhas) e três produtos (colunas: suco, água, chá). A produção, em milhares de litros, foi:

A = [120 80 60; 90 70 50] (março), B = [130 75 66; 100 72 55] (abril).

a) Calcule a produção total do bimestre, A + B.

b) Calcule B − A e diga qual produto teve queda em alguma fábrica.

c) A meta de maio é 10% acima de abril. Calcule 1,1 B.

**Resposta:**

a) A + B = [120 + 130  80 + 75  60 + 66; 90 + 100  70 + 72  50 + 55]

A + B = [250 155 126; 190 142 105]

b) B − A = [130 − 120  75 − 80  66 − 60; 100 − 90  72 − 70  55 − 50]

B − A = [10 −5 6; 10 2 5]

A água teve queda na fábrica 1 (−5 mil litros).

c) 1,1 B = [1,1 · 130  1,1 · 75  1,1 · 66; 1,1 · 100  1,1 · 72  1,1 · 55]

1,1 B = [143 82,5 72,6; 110 79,2 60,5]

## Enunciado
Questão 10. Um restaurante usa, por prato, as quantidades (em kg) de carne, arroz e queijo da matriz Q. Os preços, em R$/kg, estão no vetor p:

Q = [0,20 0,10 0,05; 0,15 0 0,12; 0 0,25 0,08] (linhas: prato 1, prato 2, prato 3), p = (30, 8, 40).

a) Calcule Qp e interprete cada entrada.

b) Qual prato tem o maior custo de ingredientes?

**Resposta:**

a) Prato 1: 0,20 · 30 + 0,10 · 8 + 0,05 · 40 = 6 + 0,8 + 2 = 8,8

Prato 2: 0,15 · 30 + 0 · 8 + 0,12 · 40 = 4,5 + 0 + 4,8 = 9,3

Prato 3: 0 · 30 + 0,25 · 8 + 0,08 · 40 = 0 + 2 + 3,2 = 5,2

Qp = (8,8; 9,3; 5,2)

Cada entrada é o custo dos ingredientes de um prato, em reais: R$ 8,80 para o prato 1, R$ 9,30 para o prato 2 e R$ 5,20 para o prato 3.

b) O prato 2, com custo de R$ 9,30.

## Enunciado
Questão 11. Uma escola calcula a média de três alunos (linhas) a partir de três avaliações (colunas). Há dois critérios de peso, um em cada coluna de W:

N = [7 8 6; 5 9 8; 10 6 7], W = [0,3 0,2; 0,3 0,2; 0,4 0,6].

a) Qual é a dimensão de NW? Calcule NW.

b) Para qual aluno a troca do critério 1 pelo critério 2 é vantajosa?

**Resposta:**

a) N é 3 × 3 e W é 3 × 2, então NW é 3 × 2.

Aluno 1, critério 1: 7 · 0,3 + 8 · 0,3 + 6 · 0,4 = 2,1 + 2,4 + 2,4 = 6,9

Aluno 1, critério 2: 7 · 0,2 + 8 · 0,2 + 6 · 0,6 = 1,4 + 1,6 + 3,6 = 6,6

Aluno 2, critério 1: 5 · 0,3 + 9 · 0,3 + 8 · 0,4 = 1,5 + 2,7 + 3,2 = 7,4

Aluno 2, critério 2: 5 · 0,2 + 9 · 0,2 + 8 · 0,6 = 1,0 + 1,8 + 4,8 = 7,6

Aluno 3, critério 1: 10 · 0,3 + 6 · 0,3 + 7 · 0,4 = 3,0 + 1,8 + 2,8 = 7,6

Aluno 3, critério 2: 10 · 0,2 + 6 · 0,2 + 7 · 0,6 = 2,0 + 1,2 + 4,2 = 7,4

NW = [6,9 6,6; 7,4 7,6; 7,6 7,4]

b) Para o aluno 2, pois a média dele sobe de 7,4 para 7,6.

## Enunciado
Questão 12. Um editor de imagens aplica a rotação de 90° e a escala horizontal R = [0 −1; 1 0], S = [2 0; 0 1].

a) Calcule RS e SR.

b) Aplique as duas ao ponto (1, 0). A ordem das operações importa?

**Resposta:**

a) RS = [0 · 2 + (−1) · 0   0 · 0 + (−1) · 1; 1 · 2 + 0 · 0   1 · 0 + 0 · 1]

RS = [0 −1; 2 0]

SR = [2 · 0 + 0 · 1   2 · (−1) + 0 · 0; 0 · 0 + 1 · 1   0 · (−1) + 1 · 0]

SR = [0 −2; 1 0]

b) RS · (1, 0) = (0 · 1 + (−1) · 0, 2 · 1 + 0 · 0) = (0, 2)

SR · (1, 0) = (0 · 1 + (−2) · 0, 1 · 1 + 0 · 0) = (0, 1)

A ordem importa, pois RS ≠ SR. Em RS, o ponto primeiro é esticado e depois girado, ficando em (0, 2). Em SR, ele primeiro é girado e depois esticado na horizontal, ficando em (0, 1).

## Enunciado
Questão 13. Dois vendedores (linhas) venderam três produtos (colunas): A = [2 0 1; 1 3 2].

a) Escreva Aᵀ e dê sua dimensão.

b) Calcule AAᵀ e verifique que é simétrica. O que representa a entrada (1, 2)?

**Resposta:**

a) Aᵀ = [2 1; 0 3; 1 2]

Dimensão: 3 × 2

b) Entrada (1, 1): 2 · 2 + 0 · 0 + 1 · 1 = 4 + 0 + 1 = 5

Entrada (1, 2): 2 · 1 + 0 · 3 + 1 · 2 = 2 + 0 + 2 = 4

Entrada (2, 1): 1 · 2 + 3 · 0 + 2 · 1 = 2 + 0 + 2 = 4

Entrada (2, 2): 1 · 1 + 3 · 3 + 2 · 2 = 1 + 9 + 4 = 14

AAᵀ = [5 4; 4 14]

A matriz é simétrica, pois a entrada (1, 2) é igual à entrada (2, 1).

A entrada (1, 2) é o produto escalar entre as vendas do vendedor 1 e do vendedor 2. Ela mede o quanto as vendas dos dois se parecem (quanto mais os dois vendem os mesmos produtos, maior o valor).

## Enunciado
Questão 14. Um robô de armazém gira 90° no sentido anti-horário pela matriz R = [0 −1; 1 0].

a) Para onde vai o vetor (3, 1)?

b) Calcule R² e interprete.

c) Mostre que a rotação preserva o comprimento de (3, 1).

**Resposta:**

a) R · (3, 1) = (0 · 3 + (−1) · 1, 1 · 3 + 0 · 1)

R · (3, 1) = (−1, 3)

b) R² = [0 · 0 + (−1) · 1   0 · (−1) + (−1) · 0; 1 · 0 + 0 · 1   1 · (−1) + 0 · 0]

R² = [−1 0; 0 −1]

R² representa duas rotações de 90°, ou seja, uma rotação de 180°. Ela inverte o sentido de qualquer vetor.

c) |(3, 1)| = √(3² + 1²) = √10

|(−1, 3)| = √((−1)² + 3²) = √10

Os comprimentos são iguais, então a rotação preserva o comprimento.

## Enunciado
Questão 15. Duas operadoras de telefonia, X e Y, disputam clientes. A cada mês, 80% dos clientes de X ficam e 20% vão para Y; 70% dos de Y ficam e 30% vão para X. Assim, x(t+1) = P x(t) com P = [0,8 0,3; 0,2 0,7].

a) Partindo de x0 = (500, 500) clientes, calcule x1 e x2.

b) Verifique que (600, 400) não muda de um mês para o outro. O que isso significa?

**Resposta:**

a) x1 = (0,8 · 500 + 0,3 · 500, 0,2 · 500 + 0,7 · 500)

x1 = (400 + 150, 100 + 350)

x1 = (550, 450)

x2 = (0,8 · 550 + 0,3 · 450, 0,2 · 550 + 0,7 · 450)

x2 = (440 + 135, 110 + 315)

x2 = (575, 425)

b) P · (600, 400) = (0,8 · 600 + 0,3 · 400, 0,2 · 600 + 0,7 · 400)

P · (600, 400) = (480 + 120, 120 + 280)

P · (600, 400) = (600, 400)

O vetor não muda. Isso significa que é um estado de equilíbrio: a quantidade de clientes que sai de cada operadora é igual à quantidade que entra, então a divisão (600 em X e 400 em Y) se mantém ao longo dos meses.

## Enunciado
Questão 16. Uma sorveteria produz dois sabores. Cada lote do sabor 1 usa 2 h de máquina e 5 h de mão de obra; cada lote do sabor 2 usa 1 h de máquina e 3 h de mão de obra. Na semana há 8 h de máquina e 21 h de mão de obra.

a) Escreva o problema como Ax = b.

b) Calcule A⁻¹ e use-a para encontrar quantos lotes de cada sabor usam todos os recursos.

**Resposta:**

a) 2x + y = 8 (máquina)

5x + 3y = 21 (mão de obra)

A = [2 1; 5 3], x = (x, y), b = (8, 21)

b) det A = 2 · 3 − 1 · 5 = 6 − 5 = 1

A⁻¹ = (1 / det A) · [3 −1; −5 2]

A⁻¹ = [3 −1; −5 2]

x = A⁻¹ · b

x = (3 · 8 + (−1) · 21, −5 · 8 + 2 · 21)

x = (24 − 21, −40 + 42)

x = (3, 2)

São 3 lotes do sabor 1 e 2 lotes do sabor 2.

Conferindo: 2 · 3 + 2 = 8 ✓ e 5 · 3 + 3 · 2 = 21 ✓

# Parte 3 – Determinantes

## Enunciado
Questão 17. Um topógrafo mede os vértices de um terreno triangular em (0, 0), (8, 2) e (3, 6), em dezenas de metros. Use o determinante para calcular a área do terreno.

**Resposta:**

Como um dos vértices é a origem, usamos os outros dois vetores:

det [8 2; 3 6] = 8 · 6 − 2 · 3 = 48 − 6 = 42

Área = |42| / 2 = 21 (dezenas de metros)²

Como 1 dezena de metros = 10 m, cada unidade de área vale 10 · 10 = 100 m².

Área = 21 · 100 = 2100 m²

## Enunciado
Questão 18. Um painel solar tem a forma de um paralelogramo com lados dados pelos vetores (4, 1) e (2, 5), em metros. Calcule a área do painel.

**Resposta:**

det [4 1; 2 5] = 4 · 5 − 1 · 2 = 20 − 2 = 18

Área = |18| = 18 m²

## Enunciado
Questão 19. Em um sistema de coordenadas de um laboratório, três sensores apontam nas direções (1, 2, 3), (0, 4, 1) e (2, 1, 5).

a) Calcule o determinante da matriz que tem esses vetores como linhas.

b) Os três vetores estão em um mesmo plano? Qual é o volume do paralelepípedo que eles geram?

**Resposta:**

a) det [1 2 3; 0 4 1; 2 1 5]

Expandindo pela primeira linha:

det = 1 · (4 · 5 − 1 · 1) − 2 · (0 · 5 − 1 · 2) + 3 · (0 · 1 − 4 · 2)

det = 1 · (20 − 1) − 2 · (0 − 2) + 3 · (0 − 8)

det = 19 + 4 − 24

det = −1

b) Não estão no mesmo plano, pois o determinante é diferente de 0.

Volume = |det| = |−1| = 1

## Enunciado
Questão 20. Uma matriz A, 3×3, representa uma transformação em um programa de modelagem 3D, com det A = 5. Calcule, justificando: det(2A), det(Aᵀ), det(A⁻¹) e det(AB), sabendo que det B = −2.

**Resposta:**

det(2A) = 2³ · det A = 8 · 5 = 40 (multiplicar uma matriz 3 × 3 por 2 multiplica cada uma das 3 linhas por 2)

det(Aᵀ) = det A = 5 (a transposta tem o mesmo determinante)

det(A⁻¹) = 1 / det A = 1/5 = 0,2

det(AB) = det A · det B = 5 · (−2) = −10

## Enunciado
Questão 21. Uma prefeitura quer saber se três estações de metrô ficam em linha reta.

a) Verifique se (1, 2), (3, 6) e (5, 10) são colineares, usando o determinante com uma coluna de 1s.

b) Faça o mesmo para (1, 2), (3, 5) e (5, 10) e calcule a área do triângulo que elas formam.

**Resposta:**

a) det [1 2 1; 3 6 1; 5 10 1]

det = 1 · (6 · 1 − 1 · 10) − 2 · (3 · 1 − 1 · 5) + 1 · (3 · 10 − 6 · 5)

det = 1 · (6 − 10) − 2 · (3 − 5) + 1 · (30 − 30)

det = −4 + 4 + 0

det = 0

Como o determinante é 0, os pontos são colineares.

b) det [1 2 1; 3 5 1; 5 10 1]

det = 1 · (5 · 1 − 1 · 10) − 2 · (3 · 1 − 1 · 5) + 1 · (3 · 10 − 5 · 5)

det = 1 · (5 − 10) − 2 · (3 − 5) + 1 · (30 − 25)

det = −5 + 4 + 5

det = 4

Como o determinante é diferente de 0, os pontos não são colineares.

Área = |4| / 2 = 2

## Enunciado
Questão 22. Em um modelo de mistura de dois produtos, a matriz dos coeficientes é M = [k 2; 3 k − 1]. Para quais valores de k a matriz não é invertível?

**Resposta:**

A matriz não é invertível quando det M = 0.

det M = k · (k − 1) − 2 · 3

det M = k² − k − 6

k² − k − 6 = 0

Δ = (−1)² − 4 · 1 · (−6) = 1 + 24 = 25

k = (1 ± 5) / 2

k = 3 ou k = −2

## Enunciado
Questão 23. Uma matriz M, 3 × 3, tem det M = 7. Qual é o novo determinante em cada caso?

a) Trocar a linha 1 com a linha 2.

b) Multiplicar a linha 3 por 3.

c) Somar à linha 2 o dobro da linha 1.

d) Multiplicar a matriz inteira por 2.

**Resposta:**

a) Trocar duas linhas muda o sinal: −7

b) Multiplicar uma linha por 3 multiplica o determinante por 3: 3 · 7 = 21

c) Somar a uma linha um múltiplo de outra não muda o determinante: 7

d) Multiplicar a matriz 3 × 3 inteira por 2 multiplica o determinante por 2³: 8 · 7 = 56

# Parte 4 – Sistemas lineares

## Enunciado
Questão 24. Um estacionamento tem 40 veículos, entre motos e carros, somando 130 rodas. Monte e resolva o sistema.

**Resposta:**

m = motos e c = carros

m + c = 40

2m + 4c = 130

Da primeira equação: m = 40 − c

Substituindo na segunda:

2(40 − c) + 4c = 130

80 − 2c + 4c = 130

2c = 50

c = 25

m = 40 − 25 = 15

São 15 motos e 25 carros.

## Enunciado
Questão 25. Uma cafeteria mistura 10 kg de dois cafés: o tipo A custa R$ 30/kg e o tipo B, R$ 45/kg. A mistura deve custar R$ 360 no total. Resolva pela regra de Cramer, calculando D, Dx e Dy.

**Resposta:**

x = kg do café A e y = kg do café B

x + y = 10

30x + 45y = 360

D = det [1 1; 30 45] = 1 · 45 − 1 · 30 = 15

Dx = det [10 1; 360 45] = 10 · 45 − 1 · 360 = 450 − 360 = 90

Dy = det [1 10; 30 360] = 1 · 360 − 10 · 30 = 360 − 300 = 60

x = Dx / D = 90 / 15 = 6

y = Dy / D = 60 / 15 = 4

São 6 kg do café A e 4 kg do café B.

## Enunciado
Questão 26. Uma papelaria vende canetas (x) e cadernos (y). Classifique (SPD, SPI ou SI) e interprete geometricamente:

a) x + 2y = 10 e 2x + 4y = 20.

b) x + 2y = 10 e 2x + 4y = 25.

**Resposta:**

a) A segunda equação é a primeira multiplicada por 2 (2x + 4y = 20 → x + 2y = 10). As duas equações são iguais.

SPI (sistema possível e indeterminado). Geometricamente, as duas retas são coincidentes, então há infinitas soluções.

b) Dividindo a segunda equação por 2: x + 2y = 12,5. Mas a primeira diz x + 2y = 10. É impossível x + 2y valer 10 e 12,5 ao mesmo tempo.

SI (sistema impossível). Geometricamente, as retas são paralelas e distintas, então não se cruzam.

## Enunciado
Questão 27. Balanceie a reação de combustão do propano, a C3H8 + b O2 → c CO2 + d H2O, montando um sistema com uma equação para cada elemento. Classifique o sistema e dê a menor solução inteira positiva.

**Resposta:**

Carbono (C): 3a = c

Hidrogênio (H): 8a = 2d

Oxigênio (O): 2b = 2c + d

São 3 equações e 4 incógnitas, então o sistema é SPI (infinitas soluções proporcionais).

Fazendo a = 1:

c = 3 · 1 = 3

2d = 8 → d = 4

2b = 2 · 3 + 4 = 10 → b = 5

Menor solução inteira positiva: a = 1, b = 5, c = 3, d = 4

C3H8 + 5 O2 → 3 CO2 + 4 H2O

## Enunciado
Questão 28. Uma pessoa investiu R$ 10.000 em três aplicações, que rendem 5%, 8% e 10% ao ano. O rendimento total foi de R$ 820, e o valor aplicado a 10% é o dobro do aplicado a 5%. Quanto foi aplicado em cada uma?

**Resposta:**

x = valor a 5%, y = valor a 8%, z = valor a 10%

x + y + z = 10000

0,05x + 0,08y + 0,10z = 820

z = 2x

Substituindo z = 2x na primeira equação:

x + y + 2x = 10000

y = 10000 − 3x

Substituindo na segunda equação:

0,05x + 0,08(10000 − 3x) + 0,10(2x) = 820

0,05x + 800 − 0,24x + 0,20x = 820

0,01x = 20

x = 2000

y = 10000 − 3 · 2000 = 4000

z = 2 · 2000 = 4000

Foram aplicados R$ 2.000 a 5%, R$ 4.000 a 8% e R$ 4.000 a 10%.

Conferindo: 100 + 320 + 400 = 820 ✓

## Enunciado
Questão 29. Em uma lanchonete, três pedidos custaram:

x + 2y + z = 26

2x + y + z = 27

x + y + 2z = 27

em que x, y e z são os preços do sanduíche, do suco e da sobremesa.

a) Calcule o determinante da matriz dos coeficientes e conclua quantas soluções existem.

b) Resolva por escalonamento.

**Resposta:**

a) det [1 2 1; 2 1 1; 1 1 2]

det = 1 · (1 · 2 − 1 · 1) − 2 · (2 · 2 − 1 · 1) + 1 · (2 · 1 − 1 · 1)

det = 1 · 1 − 2 · 3 + 1 · 1

det = 1 − 6 + 1

det = −4

Como o determinante é diferente de 0, o sistema tem uma única solução (SPD).

b) L1: x + 2y + z = 26

L2 → L2 − 2 · L1: −3y − z = 27 − 52 = −25

L3 → L3 − L1: −y + z = 27 − 26 = 1

Da nova L3: z = y + 1

Substituindo na nova L2:

−3y − (y + 1) = −25

−4y − 1 = −25

−4y = −24

y = 6

z = 6 + 1 = 7

Substituindo em L1:

x + 2 · 6 + 7 = 26

x = 26 − 19 = 7

Sanduíche = R$ 7, suco = R$ 6 e sobremesa = R$ 7.

## Enunciado
Questão 30. Uma cooperativa agrícola tem três fertilizantes, com teores de (nitrogênio, fósforo, potássio) iguais a f1 = (1, 2, 1), f2 = (2, 1, 3) e f3 = (3, 3, 4).

a) Calcule o determinante da matriz que tem esses vetores como colunas. Os vetores são linearmente independentes?

b) É possível obter a composição (6, 6, 8)? E (6, 6, 9)? Classifique cada sistema.

**Resposta:**

a) det [1 2 3; 2 1 3; 1 3 4]

det = 1 · (1 · 4 − 3 · 3) − 2 · (2 · 4 − 3 · 1) + 3 · (2 · 3 − 1 · 1)

det = 1 · (4 − 9) − 2 · (8 − 3) + 3 · (6 − 1)

det = −5 − 10 + 15

det = 0

Os vetores não são linearmente independentes (são linearmente dependentes). De fato, f3 = f1 + f2, pois (1 + 2, 2 + 1, 1 + 3) = (3, 3, 4).

b) Composição (6, 6, 8):

a + 2b + 3c = 6

2a + b + 3c = 6

a + 3b + 4c = 8

L2 → L2 − 2 · L1: −3b − 3c = −6 → b + c = 2

L3 → L3 − L1: b + c = 2

As duas equações ficaram iguais, então o sistema é SPI: é possível obter (6, 6, 8), de infinitas formas. Solução geral: b = 2 − c e a = 2 − c. Por exemplo, com c = 0: a = 2 e b = 2.

Composição (6, 6, 9):

L2 → L2 − 2 · L1: b + c = 2

L3 → L3 − L1: b + c = 3

É impossível b + c valer 2 e 3 ao mesmo tempo, então o sistema é SI: não é possível obter (6, 6, 9).

## Enunciado
Questão 31. Em um trecho de ruas de mão única, 400 carros por hora entram no cruzamento A e se dividem nas ruas x1 e x2. No cruzamento B, a rua x1 recebe mais 150 carros/h e segue como x3. No cruzamento C, x2 e x3 se juntam e saem 550 carros/h.

a) Monte o sistema (o que entra em cada cruzamento é igual ao que sai) e classifique-o.

b) Escreva a solução geral e dê os valores possíveis de x1 (nenhum fluxo pode ser negativo).

c) Se obras limitarem x1 a 250 carros/h, quais são x2 e x3?

**Resposta:**

a) Cruzamento A: x1 + x2 = 400

Cruzamento B: x1 + 150 = x3

Cruzamento C: x2 + x3 = 550

Somando as duas primeiras relações: x2 = 400 − x1 e x3 = x1 + 150, então x2 + x3 = 400 − x1 + x1 + 150 = 550. A terceira equação é sempre verdadeira, ou seja, não traz informação nova.

O sistema é SPI (infinitas soluções).

b) Solução geral, com x1 = t:

x1 = t

x2 = 400 − t

x3 = t + 150

Nenhum fluxo pode ser negativo:

x1 ≥ 0 → t ≥ 0

x2 ≥ 0 → 400 − t ≥ 0 → t ≤ 400

x3 ≥ 0 → t ≥ −150 (já garantido)

Valores possíveis: 0 ≤ x1 ≤ 400 carros/h

c) x1 = 250

x2 = 400 − 250 = 150 carros/h

x3 = 250 + 150 = 400 carros/h

## Enunciado
Questão 32. Uma fábrica planeja a produção de três itens com o sistema

x + y + z = 3

x + 2y + 3z = 6

3x + 4y + az = b

a) Mostre que o determinante da matriz dos coeficientes é a − 5.

b) Classifique o sistema em função de a e b.

**Resposta:**

a) det [1 1 1; 1 2 3; 3 4 a]

det = 1 · (2 · a − 3 · 4) − 1 · (1 · a − 3 · 3) + 1 · (1 · 4 − 2 · 3)

det = (2a − 12) − (a − 9) + (4 − 6)

det = 2a − 12 − a + 9 − 2

det = a − 5

b) Se a ≠ 5: det ≠ 0, então o sistema é SPD (uma única solução), para qualquer b.

Se a = 5: escalonando,

L2 → L2 − L1: y + 2z = 3

L3 → L3 − 3 · L1: y + 2z = b − 9

Se b − 9 = 3, ou seja, b = 12: as equações são iguais → SPI (infinitas soluções).

Se b ≠ 12: as equações se contradizem → SI (sem solução).

Resumo: a ≠ 5 → SPD; a = 5 e b = 12 → SPI; a = 5 e b ≠ 12 → SI.

# Parte 5 – K-means

## Enunciado
Questão 33. Uma rede de estações meteorológicas é agrupada por (temperatura em °C, umidade em %). Os centroides atuais são c1 = (20, 70) e c2 = (30, 45).

a) Calcule a distância ao quadrado de cada estação a cada centroide e atribua cada uma a um grupo: E1 = (22, 60), E2 = (30, 40), E3 = (18, 80) e E4 = (27, 55).

b) Atualize os centroides.

**Resposta:**

a) E1 = (22, 60)

d²(E1, c1) = (22 − 20)² + (60 − 70)² = 4 + 100 = 104

d²(E1, c2) = (22 − 30)² + (60 − 45)² = 64 + 225 = 289

E1 → grupo 1

E2 = (30, 40)

d²(E2, c1) = (30 − 20)² + (40 − 70)² = 100 + 900 = 1000

d²(E2, c2) = (30 − 30)² + (40 − 45)² = 0 + 25 = 25

E2 → grupo 2

E3 = (18, 80)

d²(E3, c1) = (18 − 20)² + (80 − 70)² = 4 + 100 = 104

d²(E3, c2) = (18 − 30)² + (80 − 45)² = 144 + 1225 = 1369

E3 → grupo 1

E4 = (27, 55)

d²(E4, c1) = (27 − 20)² + (55 − 70)² = 49 + 225 = 274

d²(E4, c2) = (27 − 30)² + (55 − 45)² = 9 + 100 = 109

E4 → grupo 2

b) Grupo 1 = {E1, E3}

c1 = ((22 + 18)/2, (60 + 80)/2) = (20, 70)

Grupo 2 = {E2, E4}

c2 = ((30 + 27)/2, (40 + 55)/2) = (28,5; 47,5)

## Enunciado
Questão 34. Uma rede de lojas foi agrupada por (faturamento, número de clientes), em escalas reduzidas. O grupo 1 tem as lojas (2, 3), (4, 5) e (3, 4); o grupo 2 tem (10, 9) e (12, 11).

a) Calcule os centroides.

b) Calcule a função objetivo J.

**Resposta:**

a) c1 = ((2 + 4 + 3)/3, (3 + 5 + 4)/3) = (9/3, 12/3) = (3, 4)

c2 = ((10 + 12)/2, (9 + 11)/2) = (11, 10)

b) J é a soma das distâncias ao quadrado de cada ponto ao centroide do seu grupo.

Grupo 1:

(2, 3): (2 − 3)² + (3 − 4)² = 1 + 1 = 2

(4, 5): (4 − 3)² + (5 − 4)² = 1 + 1 = 2

(3, 4): (3 − 3)² + (4 − 4)² = 0

Grupo 2:

(10, 9): (10 − 11)² + (9 − 10)² = 1 + 1 = 2

(12, 11): (12 − 11)² + (11 − 10)² = 1 + 1 = 2

J = 2 + 2 + 0 + 2 + 2 = 8

## Enunciado
Questão 35. Um aplicativo de entregas registrou os tempos (em minutos) de seis pedidos: 2, 4, 5, 10, 11 e 25. Use o K-means com k = 2, centroides iniciais c1 = 2 e c2 = 11.

a) Faça as iterações até a convergência, mostrando as atribuições e os centroides.

b) Calcule o J final.

c) Que efeito o pedido de 25 minutos teve sobre o centroide do seu grupo?

**Resposta:**

a) Iteração 1 (c1 = 2 e c2 = 11):

| Ponto | Distância a c1 | Distância a c2 | Grupo |
| --- | --- | --- | --- |
| 2 | 0 | 9 | 1 |
| 4 | 2 | 7 | 1 |
| 5 | 3 | 6 | 1 |
| 10 | 8 | 1 | 2 |
| 11 | 9 | 0 | 2 |
| 25 | 23 | 14 | 2 |

c1 = (2 + 4 + 5)/3 = 11/3 ≈ 3,67

c2 = (10 + 11 + 25)/3 = 46/3 ≈ 15,33

Iteração 2 (c1 ≈ 3,67 e c2 ≈ 15,33):

| Ponto | Distância a c1 | Distância a c2 | Grupo |
| --- | --- | --- | --- |
| 2 | 1,67 | 13,33 | 1 |
| 4 | 0,33 | 11,33 | 1 |
| 5 | 1,33 | 10,33 | 1 |
| 10 | 6,33 | 5,33 | 2 |
| 11 | 7,33 | 4,33 | 2 |
| 25 | 21,33 | 9,67 | 2 |

As atribuições não mudaram, então o algoritmo convergiu.

Grupos finais: {2, 4, 5} com c1 ≈ 3,67 e {10, 11, 25} com c2 ≈ 15,33.

b) Grupo 1:

(2 − 11/3)² = (−5/3)² = 25/9

(4 − 11/3)² = (1/3)² = 1/9

(5 − 11/3)² = (4/3)² = 16/9

Soma = 42/9 ≈ 4,67

Grupo 2:

(10 − 46/3)² = (−16/3)² = 256/9

(11 − 46/3)² = (−13/3)² = 169/9

(25 − 46/3)² = (29/3)² = 841/9

Soma = 1266/9 ≈ 140,67

J = 42/9 + 1266/9 = 1308/9 ≈ 145,33

c) O pedido de 25 minutos é um valor muito diferente dos outros (outlier). Sem ele, o centroide do grupo 2 seria (10 + 11)/2 = 10,5. Com ele, o centroide foi puxado para 15,33, longe dos outros dois pontos do grupo. Isso mostra que o K-means é sensível a outliers, porque usa a média.

## Enunciado
Questão 36. Uma imobiliária quer agrupar imóveis por (área em m², preço em R$ mil): I1 = (50, 200), I2 = (70, 400) e I3 = (90, 300).

a) Padronize cada coluna (z-score, com desvio-padrão populacional).

b) Calcule a distância entre I1 e I2 antes e depois da padronização. Qual atributo domina a distância antes de padronizar?

**Resposta:**

a) z = (valor − média) / desvio-padrão

Área:

Média = (50 + 70 + 90)/3 = 70

Variância = ((50 − 70)² + (70 − 70)² + (90 − 70)²)/3 = (400 + 0 + 400)/3 = 800/3 ≈ 266,67

Desvio-padrão = √266,67 ≈ 16,33

z(50) = −20/16,33 ≈ −1,22

z(70) = 0/16,33 = 0

z(90) = 20/16,33 ≈ 1,22

Preço:

Média = (200 + 400 + 300)/3 = 300

Variância = ((200 − 300)² + (400 − 300)² + (300 − 300)²)/3 = (10000 + 10000 + 0)/3 = 20000/3 ≈ 6666,67

Desvio-padrão = √6666,67 ≈ 81,65

z(200) = −100/81,65 ≈ −1,22

z(400) = 100/81,65 ≈ 1,22

z(300) = 0/81,65 = 0

Imóveis padronizados:

I1 = (−1,22; −1,22)

I2 = (0; 1,22)

I3 = (1,22; 0)

b) Antes da padronização:

d(I1, I2) = √((70 − 50)² + (400 − 200)²)

d(I1, I2) = √(400 + 40000)

d(I1, I2) = √40400 ≈ 201,0

Depois da padronização:

d(I1, I2) = √((0 − (−1,22))² + (1,22 − (−1,22))²)

d(I1, I2) = √(1,22² + 2,45²)

d(I1, I2) = √(1,5 + 6) = √7,5 ≈ 2,74

Antes de padronizar, o preço domina a distância: ele contribui com 40000 dentro da raiz, enquanto a área contribui com apenas 400. Depois da padronização, os dois atributos ficam na mesma escala.

## Enunciado
Questão 37. Uma equipe de marketing rodou o K-means para k = 1, . . . , 6 e obteve J = 1000, 520, 180, 150, 130, 118.

a) Calcule a queda de J de cada k para o seguinte.

b) Qual k o método do cotovelo sugere? Por que não escolher k = 6, que tem o menor J?

**Resposta:**

a) k = 1 → 2: 1000 − 520 = 480

k = 2 → 3: 520 − 180 = 340

k = 3 → 4: 180 − 150 = 30

k = 4 → 5: 150 − 130 = 20

k = 5 → 6: 130 − 118 = 12

b) O método do cotovelo sugere k = 3. Até k = 3 as quedas de J são grandes (480 e 340), e a partir daí ficam pequenas (30, 20, 12), ou seja, aumentar k quase não melhora mais o agrupamento.

Não se deve escolher k = 6 só porque tem o menor J, pois J sempre diminui quando k aumenta (se k for igual ao número de pontos, J = 0). Grupos demais deixam de ser úteis e passam a separar dados que deveriam estar juntos.

## Enunciado
Questão 38. Em um agrupamento de pacientes de um hospital, o paciente P está no grupo A. Suas distâncias aos outros membros de A são 2 e 4; aos membros do grupo B, 6, 8 e 10; aos do grupo C, 9 e 11.

a) Calcule a(P), b(P) e a silhueta s(P).

b) Interprete o valor encontrado.

**Resposta:**

a) a(P) = média das distâncias aos membros do próprio grupo

a(P) = (2 + 4)/2 = 3

Média das distâncias ao grupo B = (6 + 8 + 10)/3 = 8

Média das distâncias ao grupo C = (9 + 11)/2 = 10

b(P) = menor média entre os outros grupos = 8 (grupo B)

s(P) = (b − a) / max(a, b)

s(P) = (8 − 3) / max(3, 8)

s(P) = 5/8

s(P) = 0,625

b) A silhueta varia de −1 a 1. O valor 0,625 é positivo e relativamente alto, então o paciente P está bem atribuído ao grupo A: ele está bem mais próximo do próprio grupo do que do grupo vizinho mais próximo (B).

## Enunciado
Questão 39. Uma academia agrupa seis alunos pela idade: 1, 2, 10, 11, 20 e 21 (anos acima de 18). Use o K-means com k = 3.

a) Rode com centroides iniciais 1, 2 e 10 e calcule o J final.

b) Rode com centroides iniciais 1, 10 e 20 e calcule o J final.

c) Explique a diferença e diga como evitar o problema.

**Resposta:**

a) Centroides iniciais: c1 = 1, c2 = 2 e c3 = 10

Atribuição: 1 → c1; 2 → c2; 10, 11, 20 e 21 → c3

Novos centroides: c1 = 1, c2 = 2, c3 = (10 + 11 + 20 + 21)/4 = 62/4 = 15,5

Nova atribuição: 1 → c1; 2 → c2; 10, 11, 20 e 21 → c3 (não muda, convergiu)

J = (1 − 1)² + (2 − 2)² + (10 − 15,5)² + (11 − 15,5)² + (20 − 15,5)² + (21 − 15,5)²

J = 0 + 0 + 30,25 + 20,25 + 20,25 + 30,25

J = 101

b) Centroides iniciais: c1 = 1, c2 = 10 e c3 = 20

Atribuição: 1 e 2 → c1; 10 e 11 → c2; 20 e 21 → c3

Novos centroides: c1 = 1,5, c2 = 10,5, c3 = 20,5

Nova atribuição: não muda, convergiu.

J = (1 − 1,5)² + (2 − 1,5)² + (10 − 10,5)² + (11 − 10,5)² + (20 − 20,5)² + (21 − 20,5)²

J = 6 · 0,25

J = 1,5

c) O K-means depende dos centroides iniciais e pode parar em um mínimo local. No item a), dois centroides começaram muito próximos (1 e 2), e o resultado foi ruim (J = 101). No item b), os centroides começaram bem distribuídos e o resultado foi muito melhor (J = 1,5). Para evitar o problema, pode-se rodar o algoritmo várias vezes com inicializações diferentes e escolher o menor J, ou usar a inicialização K-means++, que escolhe centroides iniciais afastados entre si.

## Enunciado
Questão 40. Na implementação vetorizada do K-means, a matriz de distâncias pode ser calculada por Dij = ‖xi‖² − 2 xiᵀcj + ‖cj‖². Considere

X = [1 0; 0 2; 3 1], C = [0 0; 2 2].

a) Calcule XCᵀ, os vetores com as normas ao quadrado das linhas de X e de C, e monte D.

b) Atribua cada ponto a um grupo. Há algum empate? Como a convenção do menor índice o resolve?

**Resposta:**

a) XCᵀ (produto escalar de cada ponto com cada centroide):

x1 · c1 = 1 · 0 + 0 · 0 = 0 e x1 · c2 = 1 · 2 + 0 · 2 = 2

x2 · c1 = 0 · 0 + 2 · 0 = 0 e x2 · c2 = 0 · 2 + 2 · 2 = 4

x3 · c1 = 3 · 0 + 1 · 0 = 0 e x3 · c2 = 3 · 2 + 1 · 2 = 8

XCᵀ = [0 2; 0 4; 0 8]

Normas ao quadrado das linhas de X:

‖x1‖² = 1² + 0² = 1

‖x2‖² = 0² + 2² = 4

‖x3‖² = 3² + 1² = 10

Normas ao quadrado das linhas de C:

‖c1‖² = 0² + 0² = 0

‖c2‖² = 2² + 2² = 8

Montando D:

D11 = 1 − 2 · 0 + 0 = 1 e D12 = 1 − 2 · 2 + 8 = 5

D21 = 4 − 2 · 0 + 0 = 4 e D22 = 4 − 2 · 4 + 8 = 4

D31 = 10 − 2 · 0 + 0 = 10 e D32 = 10 − 2 · 8 + 8 = 2

D = [1 5; 4 4; 10 2]

b) x1: 1 < 5 → grupo 1

x2: 4 = 4 → empate

x3: 10 > 2 → grupo 2

O ponto x2 está à mesma distância dos dois centroides. Pela convenção do menor índice, o empate é resolvido escolhendo o centroide de menor índice, então x2 vai para o grupo 1 (é o que acontece, por exemplo, com a função argmin, que retorna a primeira posição do menor valor).

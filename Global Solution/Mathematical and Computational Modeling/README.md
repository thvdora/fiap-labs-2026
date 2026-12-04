<div align="center">

# 🏘️ Neighborhood Action Dashboard

### Modelagem matemática de ocorrências urbanas no bairro fictício **Vila Aurora**

![Octave](https://img.shields.io/badge/GNU%20Octave-scripts-0790C0?style=for-the-badge&logo=octave&logoColor=white)
![Matemática](https://img.shields.io/badge/Cálculo-Funções%20·%20Limites%20·%20Derivadas-6C63FF?style=for-the-badge)
![Dados](https://img.shields.io/badge/Dados-100%25%20simulados-2EA44F?style=for-the-badge)
![Status](https://img.shields.io/badge/Global%20Solution-2026.2-F59E0B?style=for-the-badge)

**Disciplina:** Modelagem Matemática e Computacional · **Curso:** Ciência da Computação (1CCPA)
**Autora:** Isadora Soares Couto · **RM:** 576852

</div>

---

## 🎯 Sobre o projeto

Um dashboard de bairro precisa responder perguntas práticas: **quando uma categoria vira crítica? Quantas equipes contratar? Quantos mutirões valem a pena?**

Este trabalho responde a essas perguntas com **cálculo e simulação**, usando a categoria *limpeza* da Vila Aurora como estudo de caso. A parte teórica está no relatório em PDF e a parte computacional, em quatro scripts GNU Octave.

> ⚠️ **Cenário fictício.** Todos os dados são simulados. Nenhum dado pessoal real foi usado e o modelo não promete integração com órgãos públicos.

---

## 📦 Conteúdo do repositório

```text
📁 Mathematical and Computational Modeling
├── 📄 GS_Neighborhood_Action_Dashboard.pdf        ← relatório completo (15 páginas)
├── 📈 Exercicio_1_Grafico_Ot_e_Olinha.m           ← O(t) e sua derivada
├── 🔁 Exercicio_2_Simulacao_Ocorrencias.m         ← simulação semanal × modelo contínuo
├── 💰 Exercicio_3_Minimizacao_Custo.m             ← custo mínimo com fminbnd
└── 🚦 Exercicio_4_Simulacao_Dashboard.m           ← status Normal / Atenção / Crítico
```

---

## 🧮 Modelos e resultados

O relatório tem 5 partes. Estes são os resultados principais:

| Parte | Modelo | Resultado-chave |
|:---:|---|---|
| **1 · Funções** | `L(s) = 12 + 4s` | Atenção na **semana 5** e Crítico na **semana 10** |
| **1 · Funções** | `C(m) = 3m² − 36m + 150` | Vértice em **(6; 42)**: 6 mutirões, custo de **R$ 42 mil** |
| **2 · Limites** | `O(t) = 400·(1 − e^(−0,1t))` | Teto de **400 ocorrências** abertas |
| **2 · Limites** | `T(n) = 20 + 60/n` | Tempo de atendimento tende a **20 dias** |
| **3 · Derivadas** | `O'(t) = 40·e^(−0,1t)` | Acúmulo cai de **40/sem** para cerca de **2/sem** na semana 30 |
| **4 · Otimização** | `K(n) = 5n + 45/n` | Ótimo com **3 equipes**, custo de **R$ 30 mil/semana** |
| **5 · Octave** | 4 scripts | Simulação e gráficos que confirmam a teoria |

### 💡 Principais conclusões

- **O acúmulo se estabiliza.** Resolver 10% das ocorrências por semana contra 40 novas por semana leva ao equilíbrio `40 = 0,10·A`, ou seja, **A = 400**.
- **Dobrar a taxa de resolução reduz o teto pela metade.** A Vila Boreal resolve 20% por semana e tem teto de **200**.
- **Contratar mais equipes tem retorno decrescente.** O tempo de atendimento nunca chega a zero, porque existe uma parcela fixa de 20 dias.
- **Existe um número ideal de mutirões.** Poucos ou muitos custam R$ 69 mil, e **6** custam apenas R$ 42 mil.
- **O ótimo muda com o contexto.** Se a perda por demora dobra (`K₂ = 5n + 90/n`), o melhor passa de 3 para **4 equipes** (R$ 42,5 mil/semana).

---

## 💻 Scripts em Octave

| Script | O que faz | Saída |
|---|---|---|
| `Exercicio_1_Grafico_Ot_e_Olinha.m` | Plota `O(t)` com o teto de 400 e a derivada `O'(t)` em 52 semanas | 2 gráficos (subplots) |
| `Exercicio_2_Simulacao_Ocorrencias.m` | Compara a recorrência `A(i) = 0,9·A(i−1) + 40` com o modelo contínuo | **383,04** vs **380,09** (diferença ≈ 2,96) |
| `Exercicio_3_Minimizacao_Custo.m` | Encontra o mínimo de `C(m)` com `fminbnd` | **m = 6**, **C = 42** |
| `Exercicio_4_Simulacao_Dashboard.m` | Simula 24 semanas com reinício por mutirão | Mutirões nas semanas **10** e **20** |

### ▶️ Como executar

```bash
# Requer GNU Octave (https://octave.org) ou MATLAB
octave Exercicio_1_Grafico_Ot_e_Olinha.m
octave Exercicio_2_Simulacao_Ocorrencias.m
octave Exercicio_3_Minimizacao_Custo.m
octave Exercicio_4_Simulacao_Dashboard.m
```

---

## 🚦 Lógica do dashboard

A cada semana, `L` sobe 4 ocorrências. Ao chegar ao estado crítico, um **mutirão** reinicia a contagem em 12.

```mermaid
flowchart LR
    A["🟢 Normal<br/>L &lt; 30"] -->|"+4 por semana"| B["🟡 Atenção<br/>30 ≤ L &lt; 50"]
    B -->|"+4 por semana"| C["🔴 Crítico<br/>L ≥ 50"]
    C -->|"🧹 mutirão: L volta a 12"| A
```

| Faixa | Status | Semanas do ciclo |
|:---:|:---:|:---:|
| L < 30 | 🟢 Normal | 1 a 4 |
| 30 ≤ L < 50 | 🟡 Atenção | 5 a 9 |
| L ≥ 50 | 🔴 Crítico | 10 |

Em 24 semanas ocorrem **2 mutirões** (semanas 10 e 20) e o bairro termina a semana 24 com `L = 28` (Normal).

---

## 🛠️ Tecnologias

- **GNU Octave** para simulação, otimização numérica (`fminbnd`) e gráficos
- **Cálculo diferencial** para derivadas, pontos críticos e teste da 2ª derivada
- **Modelagem** com funções afim, quadrática, exponencial e racional

---

<div align="center">

Feito por **Isadora Soares Couto** · Ciência da Computação · Global Solution 2026.2

</div>

<div align="center">

# 🏙️ ConectaUrb

**Sistema de gerenciamento de ocorrências urbanas — direto no terminal**

![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)
![Interface](https://img.shields.io/badge/interface-terminal-black)
![Plataforma](https://img.shields.io/badge/plataforma-Windows-0078D6?logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/status-protótipo-orange)
![FIAP](https://img.shields.io/badge/FIAP-Ci%C3%AAncia%20da%20Computa%C3%A7%C3%A3o-ED145B)

[📄 Relatório Técnico](./Relat%C3%B3rio%20T%C3%A9cnico%20%E2%80%94%20ConectaUrb.pdf) ·
[🔀 Diagrama de Atividades](./Diagrama%20atividades%20%E2%80%94%20%20ConectaUrb.pdf) ·
[🎬 Vídeo Pitch](./V%C3%ADdeo_Pitch.mp4)

</div>

---

## 🎯 O problema

Ocorrências urbanas (buracos, falta de iluminação, lixo acumulado…) costumam ficar **dispersas e sem padrão**. Fica difícil saber *quais* problemas existem, *onde* aparecem e *quantos* são.

## 💡 A solução

O **ConectaUrb** reúne todas as ocorrências em um só lugar. Cada registro tem uma **categoria** e uma **região**, e o programa permite cadastrar, listar, buscar e ver estatísticas.

| | Funcionalidade | O que faz |
|---|---|---|
| ➕ | **Cadastrar** | Registra categoria + região e reordena a lista automaticamente |
| 📋 | **Listar** | Mostra todos os registros, em ordem alfabética |
| 🔎 | **Buscar por categoria** | Lista as regiões onde aquela categoria ocorre |
| 📍 | **Buscar por região** | Lista as categorias registradas naquela região |
| 📊 | **Estatísticas** | Total geral e contagem por categoria e por região |

---

## 🖥️ Demonstração

Saída real do programa (trecho):

```text
====================================
      MENU OCORRÊNCIAS URBANAS
====================================
1 - Cadastrar ocorrência
2 - Listar todas as ocorrências
3 - Buscar por categoria
4 - Buscar por região
5 - Estatísticas
0 - Sair
Escolha uma opção: 5

===== TOTAL DE OCORRÊNCIAS =====
Total de registros cadastrados: 4
================================

===== OCORRÊNCIAS POR CATEGORIA =====
Buraco: 3
Iluminação: 1
====================================

===== OCORRÊNCIAS POR REGIÃO =====
Centro: 2
Vila Nova: 2
==================================
```

---

## 🔀 Fluxo do programa

```mermaid
flowchart TD
    A([Início]) --> B{"Digitou 10<br/>para abrir o menu?"}
    B -- Não --> Z([Encerrar])
    B -- Sim --> C[Exibir menu e ler opção]
    C --> D{Opção válida<br/>0 a 5?}
    D -- Não --> E[Opção inválida!] --> C
    D -- Sim --> F{Qual opção?}
    F -- 1 --> G[Cadastrar<br/>push_back + sort]
    F -- 2 / 3 / 4 --> H[Listar ou buscar]
    F -- 5 --> I[Estatísticas]
    F -- 0 --> Z
    G --> J{"10 para voltar<br/>ou 0 para sair?"}
    H --> J
    I --> J
    J -- 10 --> C
    J -- 0 --> Z
```

---

## 🧱 Estrutura de dados

```cpp
struct Ocorrencia {
    string categoria;   // tipo da ocorrência
    string regiao;      // onde foi registrada
};

vector<Ocorrencia> listaDeOcorrencias;   // vetor dinâmico em memória
```

> ⚠️ Os dados ficam **apenas na memória**: ao encerrar o programa, os registros são perdidos.

## ⚙️ Algoritmos

| Função | Técnica | Detalhe |
|---|---|---|
| `registrarOcorrencia()` | `push_back` + ordenação | Reordena a lista a cada novo cadastro |
| `ordenarOcorrencias()` | `std::sort` + lambda | Ordena por **categoria** e, em caso de empate, por **região** |
| `buscarPorCategoria()` / `buscarPorRegiao()` | Busca sequencial | Percorre o vetor comparando o campo; avisa se nada for encontrado |
| `totalCategorias()` / `totalRegioes()` | Contagem com 3 laços | `jaContabilizada` evita contar o mesmo grupo duas vezes |
| `validarEntrada()` / `limparBuffer()` | `cin.fail` / `cin.clear` / `cin.ignore` | Impede erro ao digitar texto onde se espera número |
| `validarRegistros()` | `empty()` | Bloqueia buscas e estatísticas quando não há dados |

---

## ▶️ Como executar

**Requisitos:** compilador C++ (g++, MinGW ou MSVC).

```bash
g++ -std=c++17 main.cpp -o conectaurb
./conectaurb          # no Windows: conectaurb.exe
```

No terminal, digite **10** para abrir o menu e escolha uma opção de 0 a 5.

> 🪟 O código usa `<windows.h>` (`SetConsoleOutputCP`) só para exibir acentos no terminal do Windows. Em Linux ou macOS, remova esse `#include` e as duas linhas `SetConsole...` da `main()`.

---

## 📁 Conteúdo do repositório

```text
Data Structures and Algorithms/
├── main.cpp                           # código-fonte do programa
├── Relatório Técnico — ConectaUrb.pdf # problema, justificativa, algoritmos e desafios
├── Diagrama atividades — ConectaUrb.pdf
└── Vídeo_Pitch.mp4                    # apresentação do projeto (~3 min)
```

## 🚀 Próximos passos

- [ ] Salvar os dados em arquivo ou banco de dados (persistência)
- [ ] Criar uma interface gráfica ou web para equipes e população
- [ ] Permitir que cidadãos registrem e acompanhem ocorrências

---

## 👩‍💻 Autoria

| | |
|---|---|
| **Aluna** | Isadora Soares Couto — RM 576852 |
| **Disciplina** | Data Structures and Algorithms |
| **Curso** | Ciência da Computação — FIAP |
| **Professor** | Daniel Couto |
| **Entrega** | 19/11 |
| **GitHub** | [@thvdora](https://github.com/thvdora) |

<img src="resources/mapa/Logo_winxp.png" width="200" alt="Logo WinXP">

# Trojan.Enzinho.exe Bullet Heaven 

> Um jogo de sobrevivência em arena e combate dinâmico no estilo retro/pixel art, construído em C++23 e Raylib, inspirado na estética do Windows XP e conceitos de cibersegurança.

Projeto desenvolvido para a disciplina de **Programação Orientada a Objetos (POO)** no **Instituto Federal de Educação, Ciência e Tecnologia de São Paulo (IFSP) — Câmpus Campos do Jordão** e reutilizando assets e conceitos do meu primeiro projeto feito em phaser.

---

## 🎮 Sobre o Jogo

Em **Trojan.Enzinho.exe**, o jogador assume o controle do processo principal do sistema e deve sobreviver a hordas crescentes de ameaças digitais. O jogo adota a dinâmica *Bullet Heaven / Survivor*, onde a progressão de nível, o ritmo de disparos e a escala de inimigos aumentam dinamicamente conforme a partida avança.

### 🕹️ Principais Mecânicas

* **⚔️ Sistema de Ataque:** Disparos automáticos sincronizados com o cooldown do player e animações da sprite.
* **🧲 Atração Magnética de XP:** Inimigos eliminados dropam arquivos/pastas. Ao se aproximar, um campo de atração vetorial puxa os recursos em direção ao jogador.
* **📈 Progressão de Nível e Atributos:** O acúmulo de XP eleva o `playerLevel`, aumentando a velocidade de movimento do jogador, reduzindo o tempo de recarga dos projéteis e escalando o teto máximo de inimigos em tela.
* **🐍 Worms:** Inimigos dinâmicos com perseguição vetorial 360°. O spawn ocorre em coordenadas polares calculadas fora do *frustum* da câmera.
* **📷 Câmera Dinâmica com Clamping:** Câmera 2D que segue o jogador centralizado, com limitação matricial nos eixos do mapa impedindo a visualização do espaço fora da arena.
* **🔊 Audio Manager Integrado:** Efeitos sonoros para impactos, eliminação de malwares, coleta de XP e progressão de nível.
* **🖥️ Estética Windows XP:** Interface (HUD) estilizada no topo da tela, exibindo nível atual, barra de integridade do processador (HP) e métricas de entidades ativas.

---

## 🛠️ Tecnologias e Arquitetura

O projeto foi construído utilizando os padrões modernos do **C++23** e princípios rígidos de Programação Orientada a Objetos (POO).

* **Engine/Biblioteca Gráfica:** [Raylib](https://www.raylib.com/) (Renderização 2D, manipulação de texturas VRAM e subsistema de áudio)
* **Linguagem:** C++23
* **Ambiente / Compilador:** MinGW / `g++` (w64devkit)
* **Arquitetura e Engenharia de Software:**
  * **RAII (Resource Acquisition Is Initialization):** Gerenciamento estrito e determinístico do ciclo de vida de texturas e áudios no construtor e destrutor para prevenção de *memory leaks*.
  * **Matemática Vetorial e Trigonometria:** Cálculo de distância Euclidiana, normalização de vetores para atração de entidades e conversão de coordenadas polares para cartesianas no algoritmo de spawn.
  * **Otimização STL (Erase-Remove Idiom):** Limpeza contínua de entidades inativas (projéteis, gemas de XP e inimigos) em tempo linear $O(N)$ utilizando `std::remove_if` e expressões Lambda.
  * **Encapsulamento e OOD:** Separação de responsabilidades em classes dedicadas (`Gameplay`, `Player`, `Worm`, `CursorProjectile`).

---

## 🚀 Como Executar o Projeto Localmente

### Pré-requisitos

* **MinGW-w64** / `g++` instalado e configurado nas variáveis de ambiente (ou o ambiente de desenvolvimento da [Raylib para Windows/w64devkit](https://www.raylib.com/)).
* VS Code (opcional, mas recomendado).

### Passo a Passo

1. **Clone este repositório:**
   ```bash
   git clone [https://github.com/ArthurBrandino/Trojan.Enzinho.exe.git](https://github.com/ArthurBrandino/Trojan.Enzinho.exe_BulletHeaven 
.git)
    ```
2. **Navegue até o diretório do projeto:**
  ```bash
  cd Trojan.Enzinho.exe/CJOPROO
  ```
3.**Compilação e Execução via Terminal (PowerShell / CMD):**
  ```bash
  g++ src/*.cpp -o launch.exe -I C:/raylib/raylib/src -L C:/raylib/raylib/src -lraylib -lopengl32 -lgdi32 -lwinmm
  .\launch.exe
  ```
4.**Execução via VS Code:**

Abra a pasta do projeto no VS Code.

Selecione a opção Run na aba Run & Debug (Ctrl + Shift + D).

Pressione F5 para compilar e rodar automaticamente.

👨‍💻 Autores

Desenvolvido por: Arthur Brandino | Artes feitas por: Nicholas Koedel

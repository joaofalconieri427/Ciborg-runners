# Guia dos Alunos — Ciborg Runner (Kit Modular 2D em Godot 4)

Bem-vindo ao seu protótipo base de jogo 2D estilo **Mario**!  
Tudo neste projeto foi organizado em **blocos modulares** para você editar, duplicar e construir o **seu próprio jogo** sem dor de cabeça.

---

## Controles do Jogo
- **Mover:** `A` / `D` ou `Setas Esquerda / Direita`
- **Pular:** `Espaço`, `W`, `Seta Cima` ou `Z`
  - **Pulo curto vs. alto:** toque rápido para pulinho, segure para pular mais alto!
  - **Super-quique estilo Mario:** segure o botão de Pular ao pisar na cabeça de um inimigo para quicar bem alto!
- **Pausar:** `Esc` ou `P`
- **Reiniciar fase rápido:** `R`

---

## 1. Como Personalizar o Personagem

### Opção A — Dentro do próprio jogo (rápido!)
1. Rode o jogo (`F5`) e clique em **★ PERSONALIZAR HERÓI**.
2. Mude o nome, cores do corpo/detalhes/visor, acessório (`Antena`, `Boné`, `Coroa`, `Orelhas`), rastro de partículas e estilo de física (`Clássico`, `Pulo Alto + Duplo`, `Turbo`).

### Opção B — Colocar seu próprio desenho / pixel art (Godot Editor)
1. Importe sua imagem `.png` para a pasta do projeto.
2. Abra `resources/default_player_config.tres` no Inspetor do Godot.
3. Em **Visual Personalizado**, arraste sua imagem em `Textura Customizada` (para imagem parada) **ou** crie um `SpriteFrames` com animações `idle`, `run` e `jump` em `Sprite Frames Customizado`!
4. Nesse mesmo arquivo você pode mexer na **velocidade**, **força do pulo**, **gravidade**, **pulo duplo**, **coyote time** e **vidas iniciais**.

---

## 2. Como Editar e Criar Cenários (Fases)

Abra `levels/level_01.tscn` para ver como a Fase 1 foi montada. Tudo está separado em pastas de nós:
- `Plataformas` — arraste `world/blocks/platform_block.tscn` ou `world/blocks/moving_platform.tscn`
- `BlocosEspeciais` — arraste `world/blocks/question_block.tscn` (blocos `?` que dão moedas ao bater por baixo!)
- `Inimigos` — arraste `entities/enemies/enemy_walker.tscn`
- `Moedas` — arraste `entities/items/coin.tscn`
- `Objetos` — `checkpoint.tscn`, `spring_pad.tscn` (mola) e `goal_flag.tscn` (bandeira de final de fase)
- `Perigos` — `world/blocks/hazard_spikes.tscn` (espinhos)

### Dicas de ouro no Inspetor:
- **Plataformas (`PlatformBlock`):** altere `Tamanho` (ex: `(400, 48)`), escolha o `Estilo` (`Grama`, `Neon`, `Tijolo`, `Gelo`, `Deserto`, `Customizado`), marque `Atravessavel Por Baixo` ou coloque sua própria `Textura Customizada`. A colisão e o desenho atualizam **ao vivo no editor**!
- **Plataformas Móveis (`MovingPlatform`):** mude `Deslocamento` (ex: `(200, 0)` horizontal ou `(0, -160)` vertical) — uma linha pontilhada mostra o trajeto no editor!
- **Clima / Fundo da Fase (`ThemeConfig`):** edite `resources/default_theme_config.tres` (ou duplique para criar novos climas: pôr do sol, gelo, noite neon, deserto!) e arraste em `Tema Da Fase` no nó raiz da fase.

### Como criar a Fase 2:
1. Clique com o botão direito em `levels/level_01.tscn` -> **Duplicar** -> salve como `levels/level_02.tscn`.
2. Mude `Nome Da Fase` no nó raiz (ex: `"FASE 2 - CIDADE NEON"`).
3. Na `BandeiraFinal` da **Fase 1**, preencha `Proxima Fase Cena` com `res://levels/level_02.tscn`. Pronto — ao vencer a Fase 1 aparece o botão **Próxima Fase** automaticamente!

---

## 3. Como Personalizar Inimigos
Selecione qualquer `EnemyWalker` na fase e no Inspetor:
- Marque `Usar Overrides Rapidos` para trocar rapidamente:
  - `Estilo Override`: `Drone`, `Slime`, `Cogumelo`, `Robo`
  - `Cor Override` e `Velocidade Override`
- Ou crie um novo arquivo `EnemyConfig` (`.tres`) para personalizar gravidade, pontos, se vira na beirada ou colocar sua própria `Textura Customizada`!

---

## 4. Como Trocar os Sons e Efeitos (Juice)
- O jogo já gera todos os sons e música automaticamente em `autoload/sfx_manager.gd`.
- Se quiser usar seus próprios arquivos `.wav` ou `.ogg`, basta adicioná-los no dicionário `custom_sounds` em `autoload/sfx_manager.gd` (ex: `"jump": preload("res://meus_sons/pulo.wav")`).
- Para adicionar efeitos visuais nos seus próprios scripts, use `VfxManager`:
  - `VfxManager.spawn_burst(global_position, Color.YELLOW)`
  - `VfxManager.spawn_ring(global_position, Color.CYAN)`
  - `VfxManager.spawn_confetti(global_position)`
  - `VfxManager.spawn_floating_text(global_position, "INCRÍVEL!", Color.GOLD)`
  - `VfxManager.shake_camera(0.4)`

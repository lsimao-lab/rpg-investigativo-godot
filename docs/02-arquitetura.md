# Arquitetura Técnica — Godot 4.8

## 1. Configurações Base
- Engine: Godot 4.8 Stable (GDScript tipado)
- Renderizador: Compatibility (OpenGL ES 3.0 / WebGL 2.0)
- Resolução Base: 1280x720 (Stretch Mode: canvas_items, Aspect: expand)

## 2. Estrutura de Pastas (game/)
- assets/: Modelos .glb (Kenney/Quaternius), fontes e ícones
- resources/: Instâncias .tres das pistas, falas e testes
- scenes/: Cenas empacotadas (.tscn) de mundo, personagens e UI
- src/: Scripts GDScript (autoload, resources, player, interaction, ui)

## 3. Nós Principais
- GameState (Autoload): Gerencia attributes, collected_clues, completed_checks e story_flags.
- Player.tscn: CharacterBody3D + NavigationAgent3D com raycast 3D por clique do mouse.
- IsometricCameraRig.tscn: Node3D pivô com interpolação suave e rotação discreta de 45 graus.

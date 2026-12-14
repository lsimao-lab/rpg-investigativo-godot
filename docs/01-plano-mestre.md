# Plano Mestre — RPG Investigativo 3D (Godot 4.8)

## 1. Visão e Escopo (MVP)
Protótipo jogável de RPG Investigativo 3D com câmera isométrica/angular, desenvolvido em GDScript no Godot 4.8 para PC e Web (HTML5).

- Duração estimada da demo: 10 a 15 minutos.
- Cenário: 1 ambiente fechado com 3 cômodos interligados usando kits gratuitos (Kenney / Quaternius).
- Loop principal: Explorar (point-and-click) -> Inspecionar objetos 3D -> Coletar pistas -> Interrogar suspeitos com testes de perícia -> Acusação Final.

## 2. Regras de Negócio e Mecânicas
- Fórmula de Teste: Dado 1 (1-6) + Dado 2 (1-6) + Atributo >= Classe de Dificuldade (CD).
- Dificuldades: Fácil (8), Médio (10), Difícil (12).
- Crítico (6 + 6): Sucesso automático. Falha Crítica (1 + 1): Falha automática.
- Atributos iniciais: Percepção, Lábia e Lógica começam em 1 (máximo 4), com 4 pontos livres para distribuir.
- Anti-Softlock: Falhar em um teste bloqueia apenas aquela fala; todo caso tem pelo menos 2 caminhos distintos para resolver.

## 3. Marcos (Milestones)
- v0.1-fundacao: Projeto no modo Compatibility, cenário de 3 cômodos, NavigationMesh, câmera isométrica e clique para mover.
- v0.2-investigacao: Autoload GameState, ClueResource, SkillCheckResource, objetos interativos e Diário.
- v0.3-dialogos: Painel de diálogo ramificado com testes 2d6 e cena de Acusação Final.
- v1.0-mvp: Modelos .glb (Kenney/Quaternius), iluminação leve e exportação PC/Web.

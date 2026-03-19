# SuperHeroLife - Procedimiento para Convertirte en Superhéroe

## 1. Concept & Vision

Una experiencia web inmersiva estilo "guía de campo oficial" para ciudadanos que desean unirse a la Liga de Superhéroes. El tono es absurdamente serio y pseudo-científico, gamificado con mecánicas RPG completas. Combina estética de cómic clásico con efectos modernos, sistema de misiones, logros, y un mentor IA que guía al usuario.

## 2. Design Language

### Color Palette
- Primary: #E23636 (Hero Red)
- Secondary: #1E40AF (Cosmic Blue)
- Accent: #FBBF24 (Power Yellow)
- Success: #10B981
- Background Light: #F8FAFC
- Background Dark: #0F172A
- Rank Colors: D=#10b981, C=#84cc16, B=#fbbf24, A=#f97316, A+=#ef4444, S=#ec4899, S+=#8b5cf6, Ω=#3b82f6

### Typography
- Headlines: "Bangers", cursive
- Body: "Russo One", sans-serif
- Accent: "Orbitron", sans-serif

### Motion Philosophy
- Scroll-triggered animations con stagger
- Confetti en logros
- Partículas de energía cósmica
- XP popups animados
- Sonidos opcionales (Web Audio API)

## 3. Layout & Structure

### Sections (01-06)
1. **Prerrequisitos Genéticos** - Cards estilo archivo secreto
2. **Protocolo de Activación** - Timeline con 5 pasos
3. **Calculadora de Poder** - Quiz con stats y rank
4. **Leyes del Superhéroe** - 8 leyes con citas
5. **Sistema de Misiones** - Main + Side quests con niveles
6. **Panel de Progreso** - Hero ID, stats, badges, logros

### New Sections
7. **Villanos** - Galería de antagonistas
8. **Feed de Noticias** - Noticias épicas falsas
9. **Mentor** - Chat con NPC tipo Friday

## 4. Features

### Core Gameplay
- XP & Leveling System (1000 XP por nivel)
- Mission System con 12 misiones + 3 diarias
- Rank System (D → Ω)
- Hero ID Card generada
- LocalStorage persistence

### Interactive Features
- **Mini-tareas**: Quiz antes de completar misiones épicas
- **Sonidos toggle**: Efectos con Web Audio API
- **Mentor Chat**: Consejos contextuales por nivel
- **Debug Mode**: Modificar stats manualmente
- **Compartir**: Generar texto para copiar

### Achievements (Secretos)
- "Primer Paso" - Completar primera misión
- "Salvavidas" - Completar misión de rescate
- "Velocista" - Nivel 5+
- "Carismático" - Completar misiones sociales
- "Mente Brillante" - Nivel 10+
- "Team Player" - Completar misión de equipo
- "Legendario" - Nivel 15+ o rank S+
- "Guardián" - 5000+ XP
- "Detective" - Ver sección de villanos
- "Periodista" - Ver 5 noticias
- "Conexión Cósmica" - Encontrar easter egg
- "Perfeccionista" - Completar todas las misiones

### Easter Eggs
- Konami Code → Modo debug visual
- Click en logo 5 veces → Mensaje secreto
- Hover en ciertos elementos → Mensajes ocultos

### Animations
- Scroll reveal con stagger
- Partículas de colores según sección
- Confetti en completars
- XP floats
- Modal transitions

## 5. Technical Approach

### Stack
- Single HTML file
- Vanilla JS
- CSS Custom Properties
- Canvas API (particles, confetti)
- LocalStorage
- Web Audio API (sonidos)

### Architecture
- GameState object centralizado
- Event-driven mission system
- Sound manager toggleable
- Particle system modular

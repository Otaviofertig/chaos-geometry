# CHAOS GEOMETRY

**Boss Battle Rhythm Arena** — um bullet-hell rítmico de boss fights, escrito em um único arquivo HTML, sem dependências, sem build. É só abrir no navegador e jogar.

Você desliza pelo perímetro de uma arena quadrada e enfrenta três bosses geométricos enquanto a trilha sonora orquestral é gerada em tempo real pela Web Audio API — cada batida da música dispara um ataque do boss. A música *é* o jogo.

```
CONTROLES:  ← →  mover pelo perímetro    |    X / C  atirar
```

---

## Como jogar

1. Abra [chaos-geometry.html](chaos-geometry.html) em qualquer navegador moderno (Chrome, Edge, Firefox).
2. Clique ou pressione qualquer tecla para iniciar o áudio (exigência dos navegadores).
3. No menu, use **← →** para escolher a dificuldade e **Enter / Espaço / Z / X** para começar.

> Não precisa de servidor, instalação ou conexão. Tudo — gráficos, física e som — roda no próprio arquivo.

### Objetivo

Derrote os três bosses em sequência. Sua nave anda **somente pela borda** da arena (não há movimento livre), atira em direção ao centro onde o boss fica, e precisa desviar do padrão de projéteis que pulsa no ritmo da música.

### Controles completos

| Ação | Teclado | Toque (mobile) |
|------|---------|----------------|
| Mover esquerda / direita | `←` `→` (ou `A` `D`) | toque/arraste na lateral esquerda/direita da tela |
| Atirar | `X` ou `C` (ou clique) | toque no centro da tela |
| Confirmar / avançar | `Enter` `Z` `X` `Espaço` | toque |
| Reiniciar (telas de fim) | `R` | toque |

Na tela de entrada de nome (após vencer ou morrer): `↑ ↓` mudam a letra, `← →` movem o cursor, `Enter` confirma.

---

## Mecânicas

### Os bosses

Cada boss tem escala musical, BPM, cores e padrões de ataque próprios, e progride por **3 fases** conforme perde vida:

| Boss | HP | BPM | Caráter |
|------|----|-----|---------|
| **VORTEX** | 260 | 84 | Lento e pesado — introdução |
| **HEXOR** | 360 | 102 | Mais denso e ágil |
| **NULLSHADE** | 460 | 122 | Rápido e implacável — boss final |

As fases mudam automaticamente nos limiares de vida: **fase 2** abaixo de ~67% de HP e **fase 3** abaixo de ~34%. A cada transição o boss troca de cor, a tela treme e a música ganha mais camadas (kicks dobrados, brass extra nos contratempos, BPM +10% por fase).

### Padrões de ataque

Os ataques disparam **exatamente na batida** correspondente da música:

- **Radial** — projéteis (quadrados laranja) saindo em leque do centro.
- **Aimed** — projéteis (triângulos verdes) mirados na sua posição atual, às vezes em spread de 3.
- **Spiral** — anéis de projéteis girando com o boss.
- **Laser Wall** *(fase 2+)* — uma parede é destacada com contagem de 5 segundos; ela é a **segura**, as outras três explodem. Corra para a parede avisada.
- **Sweep Laser** *(fase 2+)* — um feixe carrega por ~1,2s e varre o perímetro pelo caminho mais curto até você. É um pouco mais rápido que sua velocidade máxima: **fuja**.

### Dificuldade

| Nível | Dano seu | Velocidade do boss | HP do boss |
|-------|----------|--------------------|------------|
| **FÁCIL** | 1.6× | 0.7× | 0.8× |
| **NORMAL** | 1.0× | 1.0× | 1.0× |
| **DIFÍCIL** | 0.8× | 1.35× | 1.5× |

### Placar

As pontuações são salvas localmente (`localStorage`), com um **top 5 separado por dificuldade**. Ao terminar você digita um nome de 3 letras para o leaderboard.

---

## Por dentro

Tudo vive em [chaos-geometry.html](chaos-geometry.html) (~2.2k linhas): markup, CSS e JavaScript em um arquivo só.

- **Renderização** — `<canvas>` 2D, resolução base 620×620 escalada para a janela.
- **Áudio procedural** — uma engine completa de síntese sobre a Web Audio API: kit de bateria estilo taiko/orquestral (`kick`, `snare`, `timpani`, pratos), instrumentos (`cello`, `brass`, `strings`, `choir`, `organ`, `arp`) e um master bus com compressor + reverb de all-pass. Nenhum arquivo de som é carregado — tudo é gerado em runtime.
- **Sincronia ritmo↔jogo** — um scheduler (`schedLoop` / `onBeat`) agenda música e ataques na mesma grade de batidas, então o que você ouve e o que você desvia estão sempre alinhados.
- **Movimento no perímetro** — `perimPos(t)` mapeia um parâmetro `t` em `[0,1)` para coordenadas ao longo da borda quadrada; jogador, projéteis de parede e lasers usam esse mesmo sistema.

### Estados do jogo

`menu → playing → bosswin → (próximo boss) → gameclear → leaderboard`, com `dead` para derrota. Vencer um boss leva ao próximo; vencer todos os três leva à tela de "game clear".

---

## Estrutura

```
chaos-geometry/
├── chaos-geometry.html   # o jogo inteiro
└── README.md             # este arquivo
```

## Créditos

Feito como um experimento de jogo "tudo em um arquivo" — bullet-hell + música procedural sincronizada. Sinta-se à vontade para abrir o HTML e mexer nos `BOSSES`, nos padrões de `onBeat` ou na engine de áudio.

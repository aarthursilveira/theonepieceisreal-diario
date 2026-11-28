# Diário de alterações — theonepieceisreal

Registro do que foi feito no jogo, para organizar o trabalho entre a dupla. Sem código: só o que mudou, por quê, o que foi testado e o que falta.

## 2026-11-28 — Agarrão (ataque especial desarmado, tecla X)

### O que é
Primeiro ataque especial do jogo. No modo combate, a tecla X faz um bote para agarrar quem está na frente. O resultado depende de como o alvo está:

| Situação do alvo | O que acontece | Dano |
|---|---|---|
| De frente e defendendo (ou aparando) | **Suplex**: arranca a guarda, dá a volta por trás sem soltar a cintura, trava e faz a ponte, cravando a cabeça do outro no chão | 15 |
| Sem defesa ou de costas | **Arremesso**: joga o outro para o alto e chicoteia de costas no chão | 18 |
| Ninguém ao alcance | **Errou**: passa reto correndo e freia | — |

- Recarga de 6 segundos.
- Enquanto os dois estão presos no golpe, ninguém de fora acerta nenhum deles.

### Animação (feita no Blender)
- Os dois corpos seguem física: pés plantados, centro de gravidade, esforço para levantar e peso batendo no chão.
- Sem partes do corpo atravessando uma na outra.
- O tronco acelera depois das pernas (cadeia cinética).
- Ajuste a pedido: quem agarra **não tira mais as mãos** da vítima enquanto dá a volta por trás. As mãos escorregam pela cintura até a trava. A vítima levanta o braço numa meia guarda para abrir espaço.
- No jogo, os dois personagens fazem exatamente o caminho do Blender. No contato, a diferença de distância real se ajusta em 0,12 s, sem salto. No fim, cada um fica onde o clipe termina e volta à física normal.

### Sons (todos já existentes no jogo)
- **Mãos fecham:** baque surdo do bloqueio.
- **Guarda arrancada:** som de quebra de guarda, com efeito visual pequeno (o tamanho normal cobria a volta por trás).
- **Impacto no chão:** soco pesado, com congelamento curto de quadro e tremor de câmera para quem está envolvido.
- **Passos e quedas:** sons do tipo de chão, nos instantes em que o pé planta ou o corpo bate (medidos na animação).
- **Bote:** whoosh do dash. **Freada ao errar:** derrapada.

### O que foi testado
- Os três casos (suplex, arremesso e erro) no modo Play do Studio, com dois bonecos controlados por script.
- Dano confirmado: 15 no suplex e 18 no arremesso.
- No erro, o personagem anda 8,9 studs, como no Blender.
- Vídeo gravado a 30 quadros por segundo, com som, conferido quadro a quadro.
- A pose de braços abertos ao levantar do suplex foi comparada com o Blender: é igual (ele se equilibrando).

### O que ainda falta testar
- Com um jogador de verdade agarrando ou sendo agarrado (o teste foi só com bonecos).
- Com lag e no celular.
- Em lugar apertado ou com desnível: os corpos seguem o caminho sem olhar parede nem degrau, então alguém pode atravessar parede.

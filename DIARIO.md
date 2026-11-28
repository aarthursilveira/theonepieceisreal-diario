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

## 2026-11-28 — Ajustes de combate: andar batendo, stun, parry e dash

### Andar enquanto bate (M1)
- Antes, quem batia ficava parado e virado para o alvo até o fim do soco. Agora dá para andar e girar livremente no meio do combo, na velocidade da defesa (8, contra 16 andando).
- Durante o soco não dá para pular nem dar dash, como antes.
- Os bandidos continuam parados e virados para o alvo quando batem.
- As pernas acompanham a caminhada enquanto o tronco e os braços socam, e os passos tocam no tempo dos pés (antes os pés deslizavam e o som tocava sozinho).
- A volta para a guarda andando entre um soco e outro entra aos poucos (0,15 s). Sem isso, a animação dava um estalo entre os socos.

### Stun de quem apanha
- Todos os 5 socos do M1 agora dão 0,45 s de stun (antes iam de 0,60 a 0,80 s).
- Durante o stun, o jogador anda devagar (metade da velocidade da defesa), sem correr, pular, bater ou dar dash. Os bandidos continuam travados.
- Com 0,45 s, o stun acaba um pouco antes do próximo soco do combo chegar (que vem entre 0,48 e 0,59 s depois). O combo deixou de prender por completo.

### Parry
- Janela de parry: 0,30 s (antes 0,16 s).
- Recarga depois de errar o parry: 0,70 s (antes 0,34 s).
- Apanhando no combo, dá para tentar o parry a partir de 0,30 s depois de cada soco, antes do próximo. Segurar F nesse intervalo não levanta a guarda: só o parry vale. Se o parry acerta, o stun acaba na hora e dá para contra-atacar.
- Quem leva parry fica 0,6 s em stun: anda devagar, como quando leva soco, e não consegue atacar.
- O soco 5 (fecho) e o crítico não têm janela de parry no meio do stun.

### Quebra de guarda
- Stun de 1,8 s (antes 0,95 s): totalmente parado e sem conseguir atacar. Vale também quando o parry quebra a postura de quem atacou.

### Dash
- Dash lateral e dash para frente/trás agora têm recargas separadas (2 s cada).
- Novo dash para trás: Q segurando S. O personagem continua olhando para a frente durante o dash.
- A animação do dash para trás é provisória: a rolada para frente tocada ao contrário. Falta fazer um clipe próprio.

### O que foi testado
- No modo Play do Studio, num chão plano, com o personagem e um boneco controlados por script:
  - velocidade batendo (8,7) e andando (16);
  - giro no meio do combo;
  - passada das pernas durante o soco;
  - suavidade entre socos: o maior salto de pose andando caiu de 158° para 92°, igual ao de parado.
- Stun do soco: velocidade de 4 e pulo bloqueado durante o stun.
- Parry no meio do combo, em vários tempos, simulando a lógica do combate: apertar cedo é recusado, apertar no tempo certo apara e libera o contra-ataque.
- Stun do parry (0,62 s lento, sem atacar) e da quebra de guarda (1,80 s parado, sem atacar).
- Dash: recargas separadas e dash para trás sem virar o corpo.

### O que ainda falta testar
- Jogador contra jogador de verdade, com lag e no celular.
- Os valores novos de parry (0,30 s de janela e 0,70 s de recarga) ainda não foram testados em jogo. Com janela de 0,30 s, escapar do combo ficou fácil. Se precisar de mais timing, dá para fazer o parry valer só a partir de 0,40 s depois do soco.
- Andar de lado enquanto bate.
- Como o dash para trás fica visualmente.

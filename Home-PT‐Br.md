
# 📰👽 Q64P — Queiroz Junior 64-bit Protocol

## A Caixa Preta dos Dados / The Black Box of Humanity

**10 palavras de 64 bits. Tá tudo ali. Não precisa mais que isso.**

**DE 10, TIRA 9 DA TOMADA**

Simuladores públicos, licença MIT: https://github.com/jrqsoft

## O header — 80 bytes exatos no fio

| Palavra | Campo | Offset | Função |
|---|---|---|---|
| 0 | `src_ip` | 0 | IP de 64 bits da origem |
| 1 | `src_geo` | 8 | Geolocalização da origem, preenchida pela aplicação com permissão do usuário. 0 = privacidade / oculta |
| 2 | `dst_geo` | 16 | Geolocalização do destino |
| 3 | `dst_ip` | 24 | IP de 64 bits do destino |
| 4 | `first_hop_geo` | 32 | Cravado pelo primeiro roteador, o da operadora, na posição fixa, sem mover o payload |
| 5 | `port` | 40 | Porta de 64 bits, ~18,4 quintilhões de canais |
| 6 | `payload_len` | 48 | Comprimento dos dados |
| 7 | `framer` | 56 | Framer, sincronismo e enquadramento |
| 8 | `guardian_ctrl_0` | 64 | Palavra livre: guardião, roteamento, chave, ou o que a corporação quiser |
| 9 | `guardian_ctrl_1` | 72 | Palavra livre: integridade, máscara, estado, ou o que a corporação quiser |

Na RAM, a struct alinhada em 64 tem `sizeof` 128, não 80: o alinhamento arredonda o tamanho para múltiplo de 64. No fio são 80 bytes exatos. Veja `q64p_header.h`.

## Privacidade sem esconderijo pra bode

O `src_geo` é do usuário e da aplicação: se ele não deixou usar localização, vem zerado, e isso não é crime, é privacidade.

O `first_hop_geo` não é do usuário. Quem crava é o primeiro roteador da operadora, na passagem, em posição fixa. O usuário esconde a casa dele, mas não esconde de onde o pacote entrou na rede. VPN troca o caminho, não troca o começo do caminho: antes de qualquer túnel, o pacote entra numa operadora, pelo celular, pela fibra, por algum ponto de acesso.

Para funcionar como regra, a operadora precisa sobrescrever o campo sempre, sem confiar no que veio escrito, e o carimbo precisa de assinatura no guardião, senão qualquer um reescreve depois.

## Validação em três fases

1. **Fase 1, registrador:** AND, OR, XOR. `src_geo` coerente, ou `src_ip` batendo com `first_hop_geo`. Passou, aceita. A maioria do tráfego real sai aqui, no barato, em velocidade de silício.
2. **Fase 2, base de dados:** IP confere com os últimos acessos daquele usuário, mesma operadora, mesma região de costume. Conferiu, aceita.
3. **Fase 3, análise pesada:** só para quem falhou nas duas primeiras. Aí sim chama serviço à parte e decide se é bode ou gente viajando, trocando de chip, usando VPN legítima.

Quem é real sai cedo e barato. Quem é bode paga o custo da análise, ou morre no buffer, sem processar nada.

## Números medidos

- Teste de difusão: 10.000 blocos, ida e volta 100% OK. Avalanche com difusão: 31,93 de 64 bits (49,9%). Sem difusão: 1,00.
- Demo encapsulada em TCP/IP: 11 de 11 testes PASS, frame corrompido e origem banida descartados na recepção.
- Força bruta a 1 milissegundo por tentativa: 584 milhões de anos.

*Simulador em Python, cifra não auditada, demonstração pública para medir. Não é para proteger dado real.*

## O buraco negro

Não é o silício. É a torre do inchaço: 40 anos de software empilhado, bilhões de arquivos, trilhões de linhas, camada em cima de camada queimando energia continental.

O Q64P conserta o fio da rede. Agora precisamos de IA bare-metal para reescrever, purgar e recuperar bilhões de arquivos inchados.

**PROCURA-SE: PARCEIRO PESO-PESADO PRA IA BARE-METAL**

Tiozão busca parceiro pra IA dele. Metal raiz, pra jogar farelo 40 anos de desperdício, aquela fila de prejuízo da Terra até Saturno, de nota de cem.

**Tampar o buraco negro. Tirar 9 de 10 data centers da tomada no mundo todo.**

---

Copyright (c) 2026 Queiroz Junior — JRQ Soft / Jornal da Área 51. 
Licença MIT.

#JornalDaArea51 #Tiozao #DJJuninhoQ #Q64P #JRQSoft #MetalRaiz
a
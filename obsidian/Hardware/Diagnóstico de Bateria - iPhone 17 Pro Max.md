---
title: Diagnóstico de Bateria — iPhone 17 Pro Max
date: 2026-12-24
tags:
  - hardware/iphone
  - bateria
  - diagnóstico
  - troubleshooting
aparelho: iPhone 17 Pro Max
status: aguardando-teste
---

# Diagnóstico de Bateria — iPhone 17 Pro Max

> [!abstract] Resumo em uma linha
> A bateria está **saudável**. O consumo alto no dia a dia vem do **WhatsApp**, e a queda brutal durante o apagão foi o **rádio celular caçando sinal** depois que o Wi-Fi caiu junto com a luz.

---

## Dados do aparelho

| Campo | Valor |
|---|---|
| Modelo | iPhone 17 Pro Max |
| Data de fabricação | dezembro de 2025 |
| Primeiro uso | fevereiro de 2026 |
| Tempo de uso | ~10 meses |
| Saúde da bateria | Normal |
| Capacidade máxima | **96%** |
| Número de ciclos | **269** |
| Modo de alimentação | Adaptável |
| Limite de carga | 80% |
| Brilho automático | **Desativado** |

---

## Análise 1 — A bateria está saudável

A Apple projeta **80% de capacidade em 1000 ciclos** nos modelos recentes.

```
Projeção linear em 269 ciclos:  100 - (20 × 269/1000)  =  94,6%
Valor real medido:                                        96,0%
```

**Está acima da curva esperada.** Não há defeito de hardware.

### Ritmo de ciclos

```
269 ciclos ÷ ~313 dias  ≈  0,86 ciclos/dia
Projeção anual          ≈  314 ciclos/ano
1000 ciclos em          ≈  3,2 anos
```

> [!note] Correção de uma análise anterior
> Numa primeira leitura eu estimei ~6 meses de uso e classifiquei o ritmo como "muito pesado" (~490 ciclos/ano). Com a data correta — ~10 meses desde o primeiro uso — o ritmo real é **~314 ciclos/ano, ou seja, uso moderado e dentro do normal**. A conclusão de que a bateria está saudável não muda; o que muda é que o desgaste está mais lento do que eu disse.

---

## Análise 2 — Consumo diário

**Média: 125% por dia · Hoje: 134%**

Ou seja: consome mais de uma bateria inteira por dia.

### Atividade de apps (dia medido)

| App | % da bateria | Tela | Segundo plano |
|---|---|---|---|
| **WhatsApp** | **74%** | 2h34 | **3h11** |
| Instagram | 15% | 50min | 11min |
| Tela de Início e Bloqueada | 11% | 35min | — |

> [!warning] WhatsApp é o ponto fora da curva
> 74% de toda a bateria do dia é **desproporcional** — mensagens de texto não consomem assim. As **3h11 em segundo plano** são o sinal mais forte.
>
> Causas prováveis:
> - **Chamadas de vídeo ou voz** — a atividade mais cara que existe em bateria de celular
> - **Download automático de mídia** — fotos e vídeos de grupos baixando sozinhos

### Taxa de descarga em uso normal

```
Carregado até 80% às 18:14  →  51% às 21:56
29% em 3h42  ≈  7,8% por hora
```

Alto, mas coerente com uso ativo de tela.

---

## Análise 3 — O episódio do apagão ⚠️

> [!danger] Esse é o sintoma anormal
> **45% → 11% em 1h30, sem uso.**
>
> ```
> 34% ÷ 1,5h  =  ~23% por hora em repouso
> Esperado em repouso:  1 a 2% por hora
> Desvio:  15 a 20× o normal
> ```

### Explicação: a cascata da queda de luz

1. Falta energia → **o roteador desliga junto**
2. O iPhone perde o Wi-Fi e migra tudo para a rede celular
3. O sinal já era fraco (**2 de 4 barras** nas capturas)
4. Sem Wi-Fi e com sinal ruim, o rádio **sobe para potência máxima e procura torre continuamente**
5. As próprias antenas da região ficam em bateria reserva ou saem do ar, e todo o bairro migra para celular ao mesmo tempo → rede congestionada, sinal oscilando

**Um iPhone caçando sinal é o maior dreno que existe fora de jogos e videochamada.** Consegue queimar 20%+ por hora sem a tela nunca acender.

> [!question] Pendente de confirmação
> A lanterna foi usada durante o apagão? Ela consome bastante e **não aparece atribuída** na lista de apps.

---

## Plano de ação

### Reduzir o consumo do WhatsApp
- [ ] Ajustes → Geral → Atualização em 2º Plano → **desativar para o WhatsApp**
      *(não afeta o recebimento de mensagens — elas chegam por notificação push, que é outro canal)*
- [ ] WhatsApp → Ajustes → Armazenamento e Dados → Download Automático de Mídia → **"Nunca"** ou só Wi-Fi

### Ajustes gerais
- [ ] Ajustes → Acessibilidade → Tela e Tamanho do Texto → **ativar Brilho Automático**
- [ ] Ajustes → Privacidade e Segurança → Serviços de Localização → trocar apps de **"Sempre"** para **"Ao Usar o App"**
- [ ] Avaliar liberar a carga até 100% (Ajustes → Bateria → Carregamento) se autonomia importar mais que longevidade

### Protocolo para o próximo apagão
- [ ] Ativar **Modo Avião** assim que a luz cair, desligando só quando precisar usar
      *(corta o rádio e elimina exatamente o comportamento que drenou a bateria)*

---

## Teste decisivo — pendente

> [!todo] Rodar com a luz normalizada
> Com Wi-Fi ligado e sinal normal: anotar a porcentagem, deixar o celular **parado e sem carregar por 1 hora**, sem mexer. Conferir depois.

| Queda em 1h | Veredito | Ação |
|---|---|---|
| **1–3%** | Era o apagão | Aparelho saudável, nada a fazer |
| **5–10%** | App travado em segundo plano | Reiniciar o iPhone e repetir o teste |
| **> 10%** | Anormal de verdade | **Acionar a Apple** |

> [!info] Garantia
> Primeiro uso em **fevereiro de 2026** — o aparelho ainda está dentro da garantia.

---

## Referências rápidas

- **Caminho do diagnóstico no iOS:** Ajustes → Bateria → *Mostrar Atividade*
- **Saúde da bateria:** Ajustes → Bateria → Saúde da Bateria
- **O que olhar na lista de apps:** não é a maior porcentagem, é o app com **tempo em segundo plano desproporcional** ao tempo em primeiro plano
- **Padrão de referência:** iPhone ocioso consome **1–2% por hora**
- **Especificação Apple:** 80% de capacidade em 1000 ciclos (iPhone 15 e posteriores)

---

*Diagnóstico registrado em 24/12/2026.*

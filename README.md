# RunPod preços: quanto custa cada GPU por hora, o que mudou no Secure Cloud e quando o Serverless sai mais barato que um Pod?

Os preços do RunPod em dezembro de 2026 vão de **US$ 0,16 por hora** (RTX A5000 no Community Cloud) até **US$ 9,29 por hora** (B300 com 288 GB de VRAM), com as escolhas mais comuns no meio: RTX 4090 a **US$ 0,34/h no Community Cloud ou US$ 0,89/h no Secure Cloud**, e H100 SXM a **US$ 2,69/h ou US$ 4,39/h**. Tudo é cobrado por segundo, sem contrato e sem mínimo mensal, então um trabalho de 37 minutos custa 37 minutos, não uma hora arredondada.

Um aviso antes da tabela: a página oficial de preços foi atualizada em 3 de dezembro de 2026, e as tarifas do Secure Cloud foram reajustadas no início do mês. Se você encontrou um artigo em português de novembro com valores diferentes para H100 e A100 no Secure Cloud, esses números já estão velhos. Os preços abaixo são em dólar americano (USD), conferidos na página oficial, e a tarifa exibida no console vale na hora do deploy, podendo variar por região e disponibilidade.

> **A escolha da maioria:** Community Cloud para experimentos e fine-tuning curto (RTX 4090 a US$ 0,34/h), Secure Cloud para produção e dados sensíveis (a mesma GPU a US$ 0,89/h). O deploy de um Pod sob demanda exige saldo equivalente a pelo menos 1 hora da configuração escolhida.
> 👉 [ver os preços atuais de todas as GPUs](https://runpod.io/pricing?ref=9vs4cwnv)

## Formas de contratar: não existem "planos", existem quatro produtos

O RunPod não tem assinatura, pacote nem cobrança por usuário. Você pré-carrega créditos e escolhe entre quatro formas de usar GPU:

| Produto | Como é cobrado | A partir de | Contratar |
| --- | --- | --- | --- |
| Pods (on-demand) | Por segundo, por GPU, sem compromisso | US$ 0,16/h | [contratar um Pod](https://runpod.io/pricing?ref=9vs4cwnv) |
| Serverless | Por hora de worker ativo, escala a zero | US$ 0,58/h | [ver tarifas de Serverless](https://runpod.io/pricing?ref=9vs4cwnv) |
| Instant Clusters | Por hora de GPU, até 64 GPUs | US$ 2,15/h | [ver tarifas de clusters](https://runpod.io/pricing?ref=9vs4cwnv) |
| Armazenamento | Por GB/mês, separado da GPU | US$ 0,05/GB/mês | [ver tarifas de armazenamento](https://runpod.io/pricing?ref=9vs4cwnv) |

## Tabela completa de preços dos Pods (dezembro de 2026)

| GPU | VRAM | Community Cloud | Secure Cloud | Contratar |
| --- | --- | --- | --- | --- |
| RTX A5000 | 24 GB | US$ 0,16/h | US$ 0,27/h | [alugar](https://runpod.io/pricing?ref=9vs4cwnv) |
| RTX 4090 | 24 GB | US$ 0,34/h | US$ 0,89/h | [alugar](https://runpod.io/pricing?ref=9vs4cwnv) |
| RTX 5090 | 32 GB | US$ 0,69/h | US$ 1,39/h | [alugar](https://runpod.io/pricing?ref=9vs4cwnv) |
| RTX A6000 | 48 GB | US$ 0,33/h | US$ 0,69/h | [alugar](https://runpod.io/pricing?ref=9vs4cwnv) |
| L40S | 48 GB | US$ 0,79/h | US$ 1,09/h | [alugar](https://runpod.io/pricing?ref=9vs4cwnv) |
| A100 SXM | 80 GB | US$ 1,39/h | US$ 2,19/h | [alugar](https://runpod.io/pricing?ref=9vs4cwnv) |
| RTX Pro 6000 | 96 GB | US$ 1,69/h | US$ 2,69/h | [alugar](https://runpod.io/pricing?ref=9vs4cwnv) |
| H100 SXM | 80 GB | US$ 2,69/h | US$ 4,39/h | [alugar](https://runpod.io/pricing?ref=9vs4cwnv) |
| H200 | 141 GB | US$ 3,59/h | US$ 5,29/h | [alugar](https://runpod.io/pricing?ref=9vs4cwnv) |
| B200 | 180 GB | US$ 5,98/h | US$ 8,99/h | [alugar](https://runpod.io/pricing?ref=9vs4cwnv) |

No Secure Cloud existem mais opções que raramente aparecem nos artigos em português: H100 NVL de 94 GB a US$ 3,19/h, H100 PCIe de 80 GB a US$ 2,89/h, A100 PCIe a US$ 2,09/h, RTX 6000 Ada a US$ 1,09/h, A40 a US$ 0,59/h, RTX 3090 a US$ 0,50/h e o topo de linha B300 (288 GB HBM3e) a US$ 9,29/h. Se o seu modelo não precisa de SXM, o H100 PCIe a US$ 2,89/h custa 34% menos que o SXM no Secure Cloud.

## Armazenamento: a conta que ninguém soma no orçamento

O preço por hora da GPU é só parte do custo. O disco do volume continua cobrando depois que o Pod para, e na tarifa dobrada:

| Tipo de armazenamento | Tarifa |
| --- | --- |
| Disco do contêiner | US$ 0,10/GB/mês |
| Volume disk com Pod em execução | US$ 0,10/GB/mês |
| Volume disk com Pod **parado** | US$ 0,20/GB/mês |
| Network volume até 1 TB | US$ 0,07/GB/mês |
| Network volume acima de 1 TB | US$ 0,05/GB/mês |
| Network volume alta performance | US$ 0,14/GB/mês |

Os números concretos: um volume de 100 GB parado custa **US$ 20 por mês**, mais do que 4 horas de H100 SXM Secure. Duzentos GB parados o mês inteiro são US$ 40. Já um network volume de 500 GB na tarifa padrão fica em torno de US$ 35/mês, e ele é a única opção que continua a US$ 0,07/GB quando o Pod para, sem dobrar. Se você só precisa dos arquivos de vez em quando, network volume ou download para a sua máquina quase sempre sai mais barato que manter um volume disk preso a um Pod parado. Quando o Pod está desligado, o disco do contêiner para de cobrar, mas os dados dele são apagados. 👉 [conferir as tarifas de GPU e armazenamento na página oficial](https://runpod.io/pricing?ref=9vs4cwnv)

## Community Cloud ou Secure Cloud?

A diferença entre as duas nuvens não é marketing: é infraestrutura. O Community Cloud roda em hosts de terceiros numa rede ponto a ponto, com confiabilidade variável, e é onde estão os preços mais baixos. O Secure Cloud roda em data centers T3/T4 com redundância alta, e é o que a própria documentação do RunPod recomenda para produção e dados sensíveis.

A mesma GPU fica de 19% a 62% mais barata no Community Cloud, com a maior diferença justamente nas placas de consumo: a RTX 4090 custa US$ 0,34 lá contra US$ 0,89 no Secure. O que pesa na decisão é que a documentação oficial confirma que o RunPod **não aceita mais novos hosts para o Community Cloud**. A capacidade existente continua funcionando, mas a oferta do segmento mais barato tende a encolher, então não vale construir um plano de produção em cima dele.

Sobre conformidade, os detalhes importam: o RunPod mantém relatório SOC 2 Type II, SOC 3 e certificado ISO 27001:2022 emitido em agosto de 2026, mas o certificado cobre o sistema de gestão, não cada produto, e a cobertura varia por região e modelo de implantação. HIPAA e GDPR são descritos como programas, não certificações. A página não deixa claro se os Pods do Community Cloud em hosts de terceiros entram na cobertura, então carga sensível vai para o Secure Cloud, sem rodeio.

Uma troca de mesma preço que vale conhecer: o H100 SXM no Community Cloud e o RTX Pro 6000 no Secure Cloud custam os mesmos **US$ 2,69/h**. Se o seu modelo cabe em 96 GB de uma placa só e confiabilidade importa, o Pro 6000 Secure é a escolha mais estável nesse patamar de preço. 👉 [comparar as duas nuvens e os preços por região](https://runpod.io/pricing?ref=9vs4cwnv)

## Serverless ou Pod? A regra dos 73%

O Serverless cobra por hora de worker ativo, também por segundo, e para de cobrar quando escala a zero. Três momentos entram na conta: o cold start (carregar o modelo na VRAM) é cobrado, os segundos de espera após a última tarefa (idle timeout, 5 segundos por padrão) são cobrados, e o download da imagem do contêiner não é cobrado. Tarifas de dezembro por worker ativo:

| Classe de GPU | VRAM | Worker ativo |
| --- | --- | --- |
| B300 | 288 GB | US$ 13,99/h |
| B200 | 180 GB | US$ 12,19/h |
| H200 | 141 GB | US$ 6,99/h |
| H100 (Pro) | 80 GB | US$ 5,89/h |
| RTX 6000 Pro | 96 GB | US$ 3,69/h |
| A100 | 80 GB | US$ 2,99/h |
| RTX 5090 | 32 GB | US$ 1,89/h |
| L40 / L40S / 6000 Ada | 48 GB | US$ 1,89/h |
| RTX 4090 (Pro) | 24 GB | US$ 1,34/h |
| L4 / A5000 / 3090 / MIG 24 GB | 24 GB | US$ 0,75/h |
| Classe 16 GB | 16 GB | US$ 0,58/h |

O worker custa mais por hora que o Pod equivalente, e a decisão é uma conta simples: **divida o preço do Pod pelo preço do worker; se a utilização real ficar abaixo desse percentual, o Serverless ganha**. No patamar de 96 GB, US$ 2,69 ÷ US$ 3,69 dá cerca de 73%: o Serverless só sai mais barato se o worker estiver ocupado menos de 73% das horas em que um Pod sempre ligado estaria rodando. Tráfego de inferência oscilante normalmente fica abaixo disso; processamento em lote rodando o dia inteiro não. Na RTX 4090 o corte é de US$ 0,89 ÷ US$ 1,34, uns 66%.

Um exemplo com números de ponta a ponta: um worker de 24 GB a US$ 0,75/h que fica ocupado 120 horas no mês custa US$ 90. Um Pod L4 no Secure Cloud a US$ 0,59/h ligado 24/7 custa cerca de US$ 430,70 no mês, então o Pod só compensa se o worker estivesse ocupado mais de 19 horas por dia. Tráfego esparso, Serverless; carga contínua, Pod. 👉 [ver as tarifas de Serverless e Pods lado a lado](https://runpod.io/pricing?ref=9vs4cwnv)

## Clusters, reservas e o que não existe mais

Os Instant Clusters cobram por hora de GPU com até 64 placas e armazenamento compartilhado: B300 a US$ 10,79, B200 a US$ 9,59, H200 SXM a US$ 6,35, H100 SXM a US$ 4,79 e A100 SXM a US$ 2,15. Clusters reservados, com capacidade garantida, SLA e prazos de 1 a 12 meses, têm preço definido só pela equipe comercial, assim como reservas de H100, B200 e L40S.

Dois pontos que costumam pegar quem vem de outras plataformas: o RunPod declara que **não vende instâncias spot ou preemptíveis** (o recurso sob demanda fica dedicado ao seu Pod), e os savings plans foram descontinuados, então a tarifa on-demand publicada é o que um comprador self-service paga. Não há mínimo mensal nem contrato nos Pods.

## Quanto sai na prática por mês

Com a hipótese de 176 horas de GPU por mês (8 horas por dia × 22 dias úteis), sem armazenamento:

| GPU | Community | Secure |
| --- | --- | --- |
| RTX 4090 | US$ 59,84 | US$ 156,64 |
| RTX Pro 6000 | US$ 297,44 | US$ 473,44 |
| H100 SXM | US$ 473,44 | US$ 772,64 |

Uma H100 SXM Secure ligada 24/7 chega a aproximadamente **US$ 3.160 por mês** (US$ 4,39 × 730 horas), o que costuma ser pior que uma reserva negociada com vendas. Em cargas pontuais, um fine-tune LoRA de modelo 7B numa RTX 4090 por 3 horas sai por cerca de US$ 1,02 no Community ou US$ 2,67 no Secure. O guia oficial de custos estima um lote de 100 mil requisições de inferência em L40S Serverless, com cerca de 4 horas de tempo faturado, na casa dos US$ 7,50 com a tarifa de dezembro (o guia original usava preços de agosto).

Três limites de conta que vêm antes da surpresa: o limite de gasto padrão é de **US$ 80 por hora** somando todos os recursos, o que uma GPU sozinha não estoura, mas múltiplas H100 ou B200 estouram rápido até o suporte elevar o limite; créditos são pré-pagos, **não reembolsáveis nem sacáveis**; e quando o saldo chega a zero, os Pods param, e os que não têm network volume são encerrados com perda dos dados. O disco do contêiner para de cobrar quando o Pod para, mas o volume disk segue a US$ 0,20/GB/mês, e network volumes continuam cobrando e podem ser excluídos se ficarem muito tempo sem uso. Ative auto-pay ou alertas de saldo baixo.

## RunPod frente a duas alternativas conhecidas

Para contexto rápido: a Lambda cobra US$ 4,29 por hora de GPU por uma H100 SXM single (leitura de novembro), praticamente empatada com os US$ 4,39 do Secure Cloud do RunPod. O Modal trabalha com planos de plataforma (Team a US$ 250/mês) mais cobrança por segundo de H100, então para equipes pequenas o RunPod economiza a taxa de plataforma, enquanto o Modal economiza o trabalho de empacotar contêineres. Ambos sem link aqui de propósito: a decisão entre eles é sobre modelo de uso, não sobre cupom.

## Perguntas rápidas

**RunPod vale a pena?** Para treinamento curto, fine-tuning e experimentos sem contrato, é um dos menores preços por hora publicados, e a cobrança por segundo favorece trabalhos curtos. Para uma API 24/7 sempre ligada, uma reserva ou máquina dedicada costuma ser mais barata que Pods por segundo.

**Tem plano grátis ou spot?** Não há plano gratuito, e o RunPod declara não vender instâncias spot ou preemptíveis. O mínimo para subir um Pod on-demand é saldo de 1 hora da configuração.

**Consigo reembolso?** Não. Os créditos pré-pagos não são reembolsáveis nem podem ser sacados, e não há assinatura para cancelar. Carregue só o que pretende usar em dias, não em meses.

**O que acontece se o saldo zerar?** Os Pods param automaticamente. Os que não têm network volume são encerrados e os dados não são recuperáveis; quem tem network volume mantém o disco, que segue cobrando até US$ 0,07/GB/mês.

**As certificações cobrem o Community Cloud?** SOC 2 Type II, SOC 3 e ISO 27001:2022 cobrem o sistema de gestão, com cobertura variável por região e implantação, e a página não esclarece os Pods em hosts de terceiros. Para dados sensíveis, Secure Cloud.

**E os cold starts?** O RunPod divulga o FlashBoot com cold start abaixo de 200 ms (número do próprio fabricante). No Serverless, o tempo de cold start entra na fatura.

## Qual escolher, em uma linha cada

- Experimentos e fine-tuning curto, sem dados sensíveis: **Community Cloud**, VRAM na medida (alugar 80 GB para um trabalho de 24 GB é o desperdício mais comum) e checkpoint em network volume.
- Produção, endpoint de inferência ou dados sensíveis: **Secure Cloud**, ou o RTX Pro 6000 Secure se 96 GB bastam e o H100 Community estiver no mesmo preço.
- Inferência com tráfego oscilante: **Serverless**, desde que a utilização real fique abaixo do ponto de equilíbrio da sua faixa de GPU.
- Processamento em lote ou uso contínuo: **Pod Secure** dimensionado, ou reserva via vendas se for 24/7.

Antes de fechar, confirme a tarifa no console para a sua região, deixe saldo de pelo menos 1 hora da configuração e decida onde o checkpoint vai morar antes do primeiro run. 👉 [abrir a página de preços e carregar créditos](https://runpod.io?ref=9vs4cwnv)

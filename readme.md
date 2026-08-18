<!--
ponderada-s03-bridge-junk-scd.md — artefato INDIVIDUAL da ponderada de modelagem dimensional avançada.
Não é parte do repositório do grupo nem do dmc.json/data model canvas coletivo — é uma análise pessoal
aplicada sobre o cubo-3 (fato_resultado_publicado) já modelado em modelos/dw_cubo_3.mmd e
docs/sprint-1/modelagem_conceitual.md. Referências usadas: ADR-005 (um fato por cubo), modelagem_conceitual.md
§5 (política de divulgação por camada), auto-estudo IBM Cognos (bridge tables) e auto-estudo ThoughtSpot (SCD).

Revisado adversarialmente em ponderada-s03-revisao-adversarial.md (mesmo espírito de
docs/sprint-1/revisao_adversarial.md do grupo). Seis achados confirmados foram aplicados abaixo;
cinco foram levantados e descartados com justificativa registrada só no arquivo de revisão.
-->
## Obsevação: 
### Utilizei o Claude no modo cowork, onde o mesmo não possibilita o compartilhamento da conversa. Dito isso, fiz o arquivo [conversa-com-o-claude.md](conversa-com-o-claude.md) onde nele coloquei os prints da conversa que tive com ele para elaborar a atividade

# Ponderada — Modelagem Dimensional Avançada: Bridge Table, Junk Dimension e SCD

## 1. Cubo escolhido e por quê

**Cubo escolhido: C3 — `fato_resultado_publicado`** (Resultados e Acervo Analítico).

- **Grão:** uma linha por indicador/resultado publicado, por pesquisa e versão de relatório.
- **Tipo de fato:** transaction fact.
- **Métricas principais:** `vl_indicador_publicado` (não aditiva — indicadores heterogêneos), `qt_empresas_consideradas` (semiaditiva), `vl_percentual_setorial` (não aditiva, razão), `vl_tempo_ate_disponibilidade` (não aditiva).
- **Dimensões:** `dim_tempo`, `dim_pesquisa`, `dim_tema_pesquisa` (conformadas com C1/C2/C4), `dim_indicador` e `dim_acervo` (próprias do cubo), `dim_perfil_acesso` (conformada com C1), `dim_execucao_carga` (linhagem).

Escolhi este cubo entre os cinco porque, junto com a política de divulgação por camada descrita em `modelagem_conceitual.md` §5 (interna / área técnica / pública, com regras de agregação e supressão diferentes), ele reúne os quatro ingredientes que essa ponderada pede em um único lugar: uma dimensão de controle de acesso que motiva a discussão de M:N vs. FK simples (`dim_perfil_acesso`), uma dimensão (`dim_acervo`) com atributos de baixa cardinalidade que precisavam ser separados do que de fato merece dimensão própria, e duas dimensões (`dim_indicador` e `dim_acervo`) com necessidades de histórico visivelmente diferentes entre si — o que evita a tentação de aplicar a mesma estratégia de SCD nas duas por precaução.

O ADR-005 (um fato por cubo) também é relevante aqui: ele já delimitou o grão do cubo-3 como estritamente **publicação**, excluindo consumo do acervo (consultas/downloads, evento ainda não registrado pela fonte). Toda a análise abaixo respeita esse grão — nada do que proponho reabre essa fronteira.

---

## 2. Relação N:N e bridge table

&emsp;**Aviso de leitura, confirmado por revisão adversarial (A1.1):** a relação documentada entre `fato_resultado_publicado` e `dim_perfil_acesso` é **1:N**, não M:N. Nada em `dw_cubo_3.mmd`, em `modelagem_conceitual.md` §5 ou na classificação de `dim_perfil_acesso` como dimensão de "domínio" (§4) sustenta uma relação muitos-para-muitos observada no cubo. A bridge table abaixo só existe sob uma premissa que **assumi deliberadamente para esta ponderada** (§2.2) — sem essa premissa, construir uma bridge table aqui seria aplicação indevida do padrão, exatamente o erro que o auto-estudo da IBM adverte contra. Antes de fechar nessa dimensão, cheguei a mapear um candidato com lastro empírico mais forte no próprio cubo — `dim_tema_pesquisa`, cuja classificação por tema é derivada de texto livre (`objetivos`) e plausivelmente multivalorada, ao contrário de `dim_perfil_acesso`, que é atributo único por linha nos dados observados. Segui com `dim_perfil_acesso` porque foi a dimensão pedida explicitamente para esta modelagem, não porque faltasse alternativa mais bem evidenciada.

### 2.1 O que o modelo documentado diz hoje

Em `dw_cubo_3.mmd`, a relação `DIM_PERFIL_ACESSO ||--o{ FATO_RESULTADO_PUBLICADO` é uma FK simples: cada linha de resultado carrega **um único** `sk_perfil_acesso`. A seção 5 de `modelagem_conceitual.md` reforça essa leitura — a anonimização é "aplicada **na carga** do recorte externo, não na apresentação", o que descreve recortes materializados por camada no ETL, não uma mesma linha compartilhada entre múltiplos perfis via join. Verifiquei também em `dados/pesquisas.csv` que os campos categóricos equivalentes (`area`, `tipo`) são sempre valor único por linha, sem sinal de lista/tag múltipla. Conclusão honesta: **como documentado hoje, `dim_perfil_acesso` não é N:N** — é 1:N clássico, resolvido corretamente por FK simples, exatamente o caso que o auto-estudo da IBM diz que **não** justifica bridge table.

### 2.2 Premissa assumida para esta ponderada

Para modelar a bridge table de forma defensável, assumo — e declaro explicitamente, como o próprio grupo faz com decisões pendentes (ex. DM8) — uma extensão de escopo: além do nível de acesso hierárquico padrão, pode existir **concessão pontual e explícita** de um resultado a mais de um perfil simultaneamente, fora da hierarquia normal (ex.: um resultado internamente sensível liberado ad hoc para um `solicitante` específico, ou compartilhado com uma `área técnica` fora do fluxo padrão, antes de estar aberto ao público). Sob essa premissa, um mesmo resultado pode ser visível a mais de um perfil ao mesmo tempo, e um mesmo perfil evidentemente abrange muitos resultados — isso é M:N genuíno, e a bridge table passa a se justificar segundo o próprio critério do auto-estudo da IBM.

### 2.3 A bridge table

**Nome:** `ponte_resultado_perfil_acesso`

| Coluna | Papel |
| :-- | :-- |
| `sk_pesquisa` | FK — parte do grão de `fato_resultado_publicado` |
| `sk_indicador` | FK — parte do grão de `fato_resultado_publicado` (junto com `sk_pesquisa`, identifica **qual resultado** está sendo liberado) |
| `sk_perfil_acesso` | FK → `dim_perfil_acesso` — o perfil que recebe a visibilidade |
| `sk_ponte_resultado_perfil` | PK própria, surrogate, **opcional** |

A PK natural `(sk_pesquisa, sk_indicador, sk_perfil_acesso)` já é suficiente para identificar cada linha de forma única; o surrogate só se justificaria por conveniência de join em alguma ferramenta específica, não como requisito estrutural do padrão — com `dim_perfil_acesso` tendo só 4 valores, o volume da ponte é pequeno (no máximo `linhas do fato × 4`).

Importante: a premissa de §2.2 é de **concessão adicional além da hierarquia padrão**, não de substituição dela — por isso `fato_resultado_publicado` mantém seu `sk_perfil_acesso` original (o perfil "dono", 1:N documentado e real) e a ponte serve só para as concessões extras e excepcionais. O diagrama da seção 5 mostra as duas relações lado a lado por esse motivo.

### 2.4 Peso de alocação: não se aplica

Nenhuma métrica aditiva do fato deve ser rateada através dessa ponte, e por isso **não há coluna de peso**:

- `vl_indicador_publicado` já é não aditiva no próprio cubo (indicadores heterogêneos) — uma métrica que não soma nem no grão original não pode ser fracionada de forma significativa entre perfis.
- `qt_empresas_consideradas` é uma propriedade do **cálculo** do indicador (quantas empresas entraram na conta), não da **visibilidade** — o perfil de acesso não altera esse número, só decide se ele pode ser mostrado. Ratear essa contagem entre perfis simultâneos não teria significado de negócio nenhum.

Essa é a distinção central que o auto-estudo da IBM faz entre dois usos de bridge table: peso de alocação é obrigatório quando a métrica precisa **permanecer aditiva** ao ser somada agrupando pela dimensão do lado M:N (ex.: território de vendas dividido entre representantes, somando 1 por linha de fato); quando a bridge existe só para **correlação/associação** — "quais perfis podem ver este resultado" — e não para dividir uma quantidade entre os membros do grupo, o peso não se aplica, e o uso correto da ponte é como **filtro**, nunca como agrupador de soma. Risco documentado: uma consulta que faz `fato → ponte → dim_perfil_acesso` e soma `vl_indicador_publicado` ou `qt_empresas_consideradas` agrupando por perfil conta o mesmo valor uma vez por perfil concedido (double counting) — a ponte deve aparecer só em `WHERE`/filtro de contexto de segurança, nunca em `GROUP BY` de agregação de métrica.

---

## 3. Junk dimension — e por que, no fim, ela não sobrevive neste cubo

&emsp;**Resultado da revisão adversarial (A2.1/A2.2), aplicado abaixo:** a junk dimension originalmente proposta (`dim_governanca_publicacao`, com dois atributos) não resiste a testar a própria pergunta que a seção 3.1 abaixo levanta e nunca respondia. Documento o raciocínio completo — inclusive o desenho que foi descartado — porque o valor pedagógico aqui está em mostrar quando o padrão **não** se aplica, não só quando ele se aplica.

### 3.1 Atributos avaliados e por que só dois entraram na disputa

| Atributo | Cardinalidade aprox. | Veredito |
| :-- | :-- | :-- |
| Camada de visibilidade (interna / área técnica / pública) | ~3 | **redistribuído para `dim_perfil_acesso`** — ver 3.2 |
| Supressão de célula aplicada (sim/não) | 2 | **redistribuído para o fato** — ver 3.2 |
| Formato do item no acervo (PDF/planilha/apresentação) | ~3–5 | descartado — já mora em `dim_acervo` |
| Status do acervo (rascunho/publicado/arquivado) | ~3 | descartado — já mora em `dim_acervo`, tratado como SCD na seção 4 |

`formato` e `status` já são atributos de `dim_acervo`, que tem identidade de negócio real (`local`, `versão` — a própria descrição do grão do cubo-3 inclui "versão de relatório"). O Design Tip 113 resolve atributos **soltos sem casa** que virariam dimensões minúsculas isoladas; puxar `formato`/`status` de dentro de uma dimensão já coesa não reduz poluição nenhuma, só fragmenta uma entidade bem modelada.

### 3.2 Por que a junk dimension foi retirada, e para onde os dois atributos foram

A pergunta que eu mesmo tinha deixado em aberto — `camada_visibilidade` é um *rollup* derivado de `dim_perfil_acesso` (interno→interna, área→área técnica, solicitante/externo→pública), ou pode divergir do perfil por regra própria? — nunca foi respondida antes de a junk dimension original ser construída assim mesmo. Resolvendo agora: comparando `modelagem_conceitual.md` §5 (3 camadas) com §4 (`dim_perfil_acesso`, 4 valores), o mapeamento por eliminação é interno→Interna, área→Área técnica, solicitante+externo→Pública/associado. **Esse mapeamento não está escrito literalmente em nenhum artefato do grupo** — é inferência, não confirmação textual, e fica registrado aqui como pendência de validação, no mesmo espírito das decisões D1–D5 do projeto.

Assumindo esse mapeamento como default (reversível se a validação mostrar o contrário):

- **`camada_visibilidade` deixa de ser atributo de junk dimension e passa a viver dentro de `dim_perfil_acesso`** como coluna de rollup — é funcionalmente dependente do perfil, não um flag independente, então não pertence a uma junk dimension (que serve para atributos *não correlacionados* entre si).
- Com `camada_visibilidade` fora, sobra só `fl_celula_suprimida` (cardinalidade 2). Um único flag isolado não paga o custo de uma tabela própria — o ganho do Design Tip 113 aparece especificamente ao combinar **dois ou mais** flags para evitar múltiplas FKs minúsculas na fato; com um só, a alternativa mais simples (e mais barata) é a correta. **`fl_celula_suprimida` vira coluna booleana direta em `fato_resultado_publicado`.**

`dim_governanca_publicacao` **não existe mais** como tabela nesta proposta. A regra de negócio que a sustentava (`fl_celula_suprimida = sim` só é possível quando `camada_visibilidade = Pública/associado`, já que a supressão por poucas empresas é mecanismo exclusivo dessa camada) continua válida e documentada — só passou a ser aplicada como constraint de carga entre uma coluna do fato e um atributo de `dim_perfil_acesso`, em vez de como combinação dentro de uma dimensão dedicada.

### 3.3 Sobre povoamento (nota histórica, mantida para registrar o raciocínio testado)

A ideia original era povoar `dim_governanca_publicacao` só com as combinações válidas de `camada_visibilidade × fl_celula_suprimida` (4 de 6 possíveis, já que `Interna+Sim` e `Área técnica+Sim` são impossíveis pela política de §5), e não com o cross-join cego — critério decisivo sendo validade semântica, não volume. O raciocínio sobre **por que não cross-join** continua correto e reaparece na seção 4, agora aplicado à combinação `camada_visibilidade × fl_celula_suprimida` como regra de integridade entre `dim_perfil_acesso` e a nova coluna do fato, não como estratégia de povoamento de uma tabela que deixou de existir.

---

## 4. Estratégia de SCD

### 4.1 `dim_indicador` — SCD2 (reconfirmado)

**Pergunta de negócio:** quando a fórmula ou a unidade de um indicador muda — cenário concreto e já pendente no próprio modelo (IND05, Representatividade setorial, com ressalva D2 sobre o denominador de mercado) —, é preciso continuar reproduzindo exatamente o número que foi publicado no passado, sob a definição vigente naquela época, não recalculado com a régua de hoje.

**Custo de SCD1 no lugar disso:** em volume e complexidade de join, SCD1 seria mais barato — nenhuma linha nova por mudança, nenhum lookup por vigência. É exatamente por isso que seria um erro: SCD1 sobrescreve a linha de `sk_indicador` em vigor, apagando a fórmula anterior — não a rotula errado, ela deixa de existir. Toda linha de fato antiga passa a "herdar" retroativamente a definição atual, tornando `vl_indicador_publicado` de períodos diferentes falsamente comparáveis, sem qualquer forma de recuperar depois qual fórmula gerou qual número. Numa métrica compartilhada externamente com associados, isso é perda de dado irrecuperável, não apenas uma tabela maior evitada.

### 4.2 `dim_acervo` (atributo `status`) — SCD1

`dim_perfil_acesso` foi descartada desta análise porque é um domínio estático de 4 categorias sem atributo que varie — SCD versiona atributos de um membro que muda, e nenhuma das 4 categorias muda de significado ao longo do tempo. Isso não é só raciocínio meu: `modelagem_conceitual.md` §4 já classifica `dim_perfil_acesso` com **Histórico: domínio**, a mesma categoria de `dim_status`, `dim_area_tecnica` e `dim_tema_pesquisa` — dimensões de referência estática que o grupo nunca rotulou como SCD1/2/3. `dim_acervo`, em compensação, tem um atributo real com transição de estado (`status`: rascunho → publicado → arquivado).

**Pergunta de negócio — corrigida após revisão adversarial (A3.3):** a formulação original desta seção citava P22 ("quem consome o acervo público precisa saber se um item está publicado agora") como a pergunta que justificaria SCD1. Essa citação estava **errada**: conferindo `docs/sprint-1/cubos-cobertura-perguntas.md`, P22 é "Quantas pesquisas no repositório?", respondida por **contagem distinta de `dim_pesquisa`** (332 finalizadas candidatas a acervo) — não por filtro de `dim_acervo.status`. P22 não usa esta dimensão. Retirando essa citação, o que sobra é mais modesto: `vl_tempo_ate_disponibilidade`, métrica já presente no fato, cobre a única pergunta temporal sustentada pelos próprios comentários de `dw_cubo_3.mmd` ("geração, aprovação, publicação"), calculada uma vez no momento da publicação — não depende de a dimensão guardar histórico de status. Nenhuma das 23 perguntas numeradas do projeto depende hoje de reconstruir o status do acervo em uma data passada.

**Custo declarado — e a honestidade sobre a força da justificativa:** SCD1 aqui é escolhido como um **default de prudência** (não pagar complexidade de versionamento sem uma pergunta comprovada que a exija), explicitamente **mais fraco** do que a justificativa de `dim_indicador`, que se apoia numa ressalva numerada e real (D2/IND05). O custo é honesto e explícito: se surgir uma necessidade de auditoria (ex. "prove que este resultado não ficou público antes da hora", ou "quantas vezes voltou de publicado para rascunho"), SCD1 não vai responder, porque a transição anterior já foi sobrescrita. Vale notar que `dim_acervo` ainda não tem tabela-fonte em `dados/` — é dimensão conceitual, sem dado real carregado — o que torna esta escolha mais especulativa que a de `dim_indicador`, e deve ser revisitada se/quando a fonte de dados do acervo existir e uma pergunta de auditoria concreta aparecer. (Nota lateral: `pesquisas.csv` mostra 1 caso real de `tipo = Errata` em 366 linhas — evidência empírica de reclassificação pontual que não existe hoje para `dim_acervo`, e que seria um argumento mais forte para SCD3 se a dimensão em questão fosse `dim_pesquisa.tipo` em vez de `dim_acervo.status`.)

---

## 5. Diagrama Mermaid da solução

&emsp;Recorte focado no que sobreviveu à revisão adversarial: a bridge table (sob a premissa assumida em §2.2) e o resultado final do teste de junk dimension — que não é uma tabela nova, é a redistribuição de `camada_visibilidade` para `dim_perfil_acesso` e de `fl_celula_suprimida` para uma coluna direta do fato (§3.2). As demais dimensões do cubo (`dim_tempo`, `dim_pesquisa`, `dim_tema_pesquisa`, `dim_indicador`, `dim_acervo`, `dim_execucao_carga`) permanecem exatamente como estão no diagrama oficial do grupo e não são repetidas aqui.

```mermaid
%% ponderada-s03-bridge-junk-scd.md — extensão do cubo-3 (fato_resultado_publicado), pós revisão adversarial.
%% Grão do fato (inalterado): uma linha por indicador/resultado publicado, por pesquisa e versão de relatório.
%% Grão da ponte: uma linha por (resultado publicado × perfil de acesso concedido).
%% Cardinalidade resolvida: um resultado publicado pode ser concedido a N perfis simultaneamente,
%% e um mesmo perfil abrange N resultados — M:N ASSUMIDO (ver §2.2, achado A1.1 da revisão adversarial;
%% no modelo documentado do grupo essa relação é 1:N) entre FATO_RESULTADO_PUBLICADO e DIM_PERFIL_ACESSO,
%% resolvido via PONTE_RESULTADO_PERFIL_ACESSO. Sem a ponte, seria preciso duplicar a linha de fato por
%% perfil concedido, multiplicando vl_indicador_publicado e qt_empresas_consideradas (double counting) —
%% por isso a ponte NÃO carrega peso de alocação, só correlaciona (ver §2.4).
%% Junk dimension DESCARTADA por revisão adversarial (A2.1/A2.2): camada_visibilidade é rollup de
%% dim_perfil_acesso (não atributo independente) e fl_celula_suprimida sozinho não paga uma tabela própria.
%% Os dois atributos foram redistribuídos: camada_visibilidade -> atributo de DIM_PERFIL_ACESSO;
%% fl_celula_suprimida -> coluna booleana direta em FATO_RESULTADO_PUBLICADO (só =sim quando camada=pública).
%% Este diagrama é individual (ponderada), não substitui nem edita modelos/dw_cubo_3.mmd do grupo.

erDiagram
    FATO_RESULTADO_PUBLICADO   ||--o{ PONTE_RESULTADO_PERFIL_ACESSO : "resultado concedido a N perfis"
    DIM_PERFIL_ACESSO          ||--o{ PONTE_RESULTADO_PERFIL_ACESSO : "perfil concedido a N resultados"
    DIM_PERFIL_ACESSO          ||--o{ FATO_RESULTADO_PUBLICADO : "perfil dono (1:N documentado)"

    FATO_RESULTADO_PUBLICADO {
        sk sk_pesquisa PK "parte do grão"
        sk sk_indicador PK "parte do grão"
        sk sk_perfil_acesso FK "perfil dono, 1:N documentado (fora da premissa M:N da ponte)"
        bool fl_celula_suprimida "sim/não — ex-junk dimension; só =sim quando dim_perfil_acesso.camada_visibilidade=pública"
        num vl_indicador_publicado "NAO ADITIVA (heterogêneo)"
        int qt_empresas_consideradas "SEMIADITIVA"
        num vl_percentual_setorial "NAO ADITIVA (razao)"
        num vl_tempo_ate_disponibilidade "NAO ADITIVA"
    }

    PONTE_RESULTADO_PERFIL_ACESSO {
        sk sk_pesquisa FK "parte do grão do fato"
        sk sk_indicador FK "parte do grão do fato"
        sk sk_perfil_acesso FK "perfil concedido sob a premissa M:N assumida"
        sk sk_ponte_resultado_perfil PK "surrogate OPCIONAL; PK natural = as 3 FKs acima"
    }

    DIM_PERFIL_ACESSO {
        sk sk_perfil_acesso PK "interno / área / solicitante / externo"
        string camada_visibilidade "ex-junk dimension; rollup: interno->interna, área->área técnica, solicitante/externo->pública (mapeamento inferido, pendente de validação)"
    }
```

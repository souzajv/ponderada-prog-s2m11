<!--
ponderada-s03-revisao-adversarial.md — revisão adversarial INDIVIDUAL, no mesmo espírito de
docs/sprint-1/revisao_adversarial.md do grupo. Regra de ouro: revisão que confirma acerto não é
revisão. Cada lente assume que HÁ erro. Ônus da prova é do achado: confirmar no texto antes de aceitar.
Aplicada sobre ponderada-s03-bridge-junk-scd.md (bridge table, junk dimension e SCD no cubo-3).
As correções confirmadas foram aplicadas diretamente no markdown revisado.
-->

# Revisão Adversarial — Ponderada de Modelagem Dimensional Avançada (Cubo-3)

&emsp;Quatro lentes, cada uma instruída a assumir que há erro em `ponderada-s03-bridge-junk-scd.md`. Cada achado só foi aceito depois de conferido contra o texto primário — `modelos/dw_cubo_3.mmd`, `docs/sprint-1/modelagem_conceitual.md` §4 e §5, `docs/adr/ADR-005-um-fato-por-cubo.md` e `docs/sprint-1/cubos-cobertura-perguntas.md` — não contra a minha própria memória da conversa.

**Veredito.** Dois achados mudam conclusões, não só rótulos: a bridge table não corresponde a nenhuma relação observada no cubo (é premissa assumida, e o texto original não deixava isso claro o bastante) e a justificativa de SCD1 para `dim_acervo` citava a pergunta P22 para um mecanismo que ela não usa. Um terceiro achado é estrutural: ao resolver a redundância que o próprio texto original levantava e nunca respondia, a junk dimension proposta deixa de se sustentar como tabela própria. A escolha de SCD2 para `dim_indicador` foi atacada duas vezes e resistiu nas duas — sai desta revisão mais bem fundamentada, não enfraquecida.

| Lente | Achados | Confirmados | Descartados |
| :-- | :-: | :-: | :-: |
| 1 — Cardinalidade da bridge table | 1 | 1 | 0 |
| 2 — Junk dimension vs. dimensão própria | 3 | 2 | 1 |
| 3 — Justificativa de SCD | 3 | 1 | 2 |
| 4 — Coerência com o restante do projeto | 4 | 2 | 2 |

---

## Lente 1 — Cardinalidade da bridge table

**A1.1 · A relação `fato_resultado_publicado` ↔ `dim_perfil_acesso` é 1:N, não M:N — a bridge table estava sendo usada indevidamente · CONFIRMADO, sem suavizar.**

`dw_cubo_3.mmd` modela `DIM_PERFIL_ACESSO ||--o{ FATO_RESULTADO_PUBLICADO` — FK simples, um único `sk_perfil_acesso` por linha de resultado. `modelagem_conceitual.md` §5 descreve recortes **materializados por camada na carga** ("a anonimização é aplicada na carga do recorte externo, não na apresentação"), não uma mesma linha visível simultaneamente a múltiplos perfis via join. E `dim_perfil_acesso` está classificada em §4 como **Histórico: domínio** — a mesma categoria de dimensões de referência estática, nunca como algo com relação dinâmica a resolver. Nenhum artefato do grupo documenta ou sugere que um resultado publicado seja concedido a mais de um perfil ao mesmo tempo. A bridge table só existe porque, no prompt 4 desta ponderada, assumi uma premissa nova (concessão pontual/ad hoc de um resultado a mais de um perfil) e a declarei como tal — mas declarar uma premissa não a torna uma relação observada, e a abertura da seção 2 do markdown original não deixava isso inequívoco antes de entrar no desenho técnico da ponte.

**Correção aplicada:** reescrita a abertura da seção 2 de `ponderada-s03-bridge-junk-scd.md` para afirmar, na primeira frase, que a relação documentada é 1:N e que a bridge table só se sustenta sob premissa assumida — sem isso, seria aplicação indevida do padrão. Também registrada, de forma mais visível, a alternativa mais forte cogitada e descartada no prompt 3 (`dim_tema_pesquisa`, com lastro em como a classificação por tema é derivada de texto livre), para deixar claro que a escolha por `dim_perfil_acesso` foi deliberada e não por falta de alternativa com mais evidência.

---

## Lente 2 — Junk dimension vs. dimensão própria

**A2.1 · `camada_visibilidade` entrou na junk dimension sem a redundância — levantada no próprio texto original — ser resolvida antes de a tabela ser construída · CONFIRMADO.**

O texto original já perguntava, em sua seção 3.1: "é preciso confirmar se ela é apenas um rollup derivado de `dim_perfil_acesso`... só entra como membro independente... se puder divergir do perfil por regra própria" — e a seção seguinte incluiu `camada_visibilidade` na tabela de combinações válidas sem nunca responder a própria pergunta que tinha levantado. Isso é inconsistência interna confirmada, independentemente de qual seja a resposta certa. Resolvendo agora: comparando `modelagem_conceitual.md` §5 (3 camadas: Interna, Área técnica, Pública/associado) com §4 (`dim_perfil_acesso`: interno/área/solicitante/externo, 4 valores), o mapeamento mais defensável por eliminação é interno→Interna, área→Área técnica, solicitante+externo→Pública/associado — não há uma quarta linha de camada para acomodar "solicitante" isoladamente. Esse mapeamento **não está escrito literalmente em nenhum artefato do grupo**; é inferência por eliminação, registrada aqui como pendência de validação, no mesmo espírito das decisões D1–D5 do projeto.

**Correção aplicada:** `camada_visibilidade` deixou de ser membro da junk dimension e passou a atributo de `dim_perfil_acesso` (rollup do próprio perfil), com a pendência de validação declarada explicitamente no texto. Se a validação mostrar que perfil e camada podem divergir por regra própria, esta correção deve ser revertida.

**A2.2 · Com `camada_visibilidade` removida, sobra só `fl_celula_suprimida` (cardinalidade 2) — um único flag não justifica uma junk dimension própria · CONFIRMADO.**

O próprio raciocínio já registrado nesta ponderada (prompt 6, sobre por que um flag isolado cabe como coluna direta na fato), aplicado de volta à própria junk dimension proposta aqui, não deixa espaço para exceção: o ganho do Design Tip 113 aparece com **dois ou mais** flags combinados; com um só, a tabela não se paga.

**Correção aplicada:** `dim_governanca_publicacao` foi retirada como tabela separada; `fl_celula_suprimida` virou coluna booleana direta em `fato_resultado_publicado`.

**A2.3 · Algum atributo teria volume de consulta ou peso analítico suficiente para merecer dimensão própria (nem junk, nem fato)? · LEVANTADO E DESCARTADO.**

Testado especificamente contra `camada_visibilidade`, que tem o maior peso semântico dos dois (é o eixo central da política de divulgação §5, com regras de agregação e supressão próprias por valor). Mesmo assim, ela não cresce, não tem hierarquia própria nem chave natural fora deste contexto — não passa no teste de identidade de negócio que justificaria dimensão própria. Descartado: a correção certa é redistribuir (A2.1/A2.2), não promover.

---

## Lente 3 — Justificativa de SCD

**A3.1 · Para `dim_indicador`, SCD2 poderia ser substituído por colunas de auditoria (fórmula/unidade) gravadas direto na linha do fato · LEVANTADO E DESCARTADO.**

Se o único objetivo fosse "reproduzir o número publicado", uma coluna de texto congelada no fato no momento da publicação bastaria, sem SK versionada. Mas `dim_indicador` carrega três atributos correlacionados (definição, fórmula, unidade) que precisam permanecer coerentes como conjunto — duplicá-los como colunas soltas em cada linha do fato denormalizaria a dimensão de volta para dentro do fato e perderia a navegação amigável por indicador em ferramentas de BI. Descartado — SCD2 continua certo, agora por uma razão mais específica (atributos correlacionados que versionam juntos) do que a formulação original.

**A3.2 · A resolução futura da decisão D2 poderia levar a reprocessar retroativamente todo `vl_percentual_setorial`, tornando SCD2 desnecessário · LEVANTADO E DESCARTADO.**

É tecnicamente possível recalcular tudo sob a nova definição assim que D2 fechar — mas isso contradiz a prática normal de auditoria e o próprio nome do fato: `fato_resultado_publicado` é "publicado" porque já foi divulgado a associados externos. Reescrever silenciosamente números já divulgados é inconsistente com a seriedade que a própria política de divulgação (§5) demonstra. Descartado — o cenário mais defensável é a mudança valer só daqui para frente, o que exige SCD2 para não perder o "antes".

**A3.3 · A pergunta de negócio citada para `dim_acervo`/SCD1 (P22) está errada — P22 não usa `dim_acervo` · CONFIRMADO, achado grave.**

Conferido em `docs/sprint-1/cubos-cobertura-perguntas.md`: P22 é "Quantas pesquisas no repositório?", respondida por **contagem distinta de `dim_pesquisa`** (332 finalizadas candidatas a acervo) — não por filtro de `dim_acervo.status`. A justificativa original citava a pergunta errada para o mecanismo errado; é exatamente o risco que esta lente pede para testar, e aqui ele se confirmou.

**Correção aplicada:** retirada a citação a P22. A parte da justificativa que não dependia dela sobrevive: `vl_tempo_ate_disponibilidade`, métrica já presente no fato, cobre a única pergunta temporal sustentada pelos comentários do próprio `dw_cubo_3.mmd` ("geração, aprovação, publicação"). Não há, hoje, nenhuma das 23 perguntas numeradas que dependa de reconstruir o status do acervo no passado. A seção 4.2 foi reescrita declarando SCD1 como um **default de prudência**, explicitamente mais fraco do que a justificativa de `dim_indicador` — não mais como se fosse uma pergunta numerada e confirmada.

---

## Lente 4 — Coerência com o restante do projeto

**A4.1 · O nome `dim_governanca_publicacao` colidia conceitualmente com "Governança de Dados do Projeto", artefato já existente no repositório (sprints 2 e 3) · CONFIRMADO (risco menor), resolvido por eliminação.**

Não é o mesmo erro do caso `dim_usuario_perfil`/`dim_perfil_acesso` citado no prompt (ali era duplicata real do mesmo conceito com dois nomes); aqui era sobreposição de termo com um artefato de escopo diferente. Como a tabela foi retirada pela correção de A2.2, este achado fica resolvido por eliminação — não sobra nome para colidir.

**A4.2 · Bridge table e/ou junk dimension violam o ADR-005 ("um fato por cubo") por introduzirem estrutura extra ao cubo? · LEVANTADO E DESCARTADO.**

Nem a ponte nem a (já eliminada) junk dimension introduzem um segundo grão ou uma segunda tabela de fato — a ponte tem grão próprio (resultado × perfil), mas é estrutura associativa, não fato; o flag de supressão virou coluna do fato existente. Descartado — ADR-005 permanece respeitado.

**A4.3 · O rótulo "versão por item" de `dim_acervo` (§4 de `modelagem_conceitual.md`) poderia já significar um esquema tipo SCD2 aplicado a todos os atributos, incluindo `status`, conflitando com a escolha de SCD1 · LEVANTADO E DESCARTADO, com ressalva.**

A leitura mais natural é que "versão por item" descreve a identidade do próprio item (uma nova versão de relatório = uma nova linha, porque "versão" já é atributo constitutivo do grão do fato) — não um mecanismo de rastrear mudança de atributo ao longo do tempo. As duas coisas são ortogonais: identidade por versão não é histórico de status dentro da mesma versão. Descartado, mas a ambiguidade não é 100% resolúvel só com o texto disponível e fica registrada como pendência de confirmação, não como certeza.

**A4.4 · A justificativa de excluir `dim_perfil_acesso` do escopo de SCD (seção 4.2 original) não citava a evidência mais forte disponível · CONFIRMADO (lacuna de citação, não de conteúdo).**

`modelagem_conceitual.md` §4 já classifica `dim_perfil_acesso` com **Histórico: domínio** — a mesma categoria de `dim_status`, `dim_area_tecnica` e `dim_tema_pesquisa`, dimensões de referência estática que o grupo nunca rotulou como SCD1/2/3. Isso confirma diretamente, não por inferência minha, que a dimensão já era tratada como estática antes desta ponderada começar.

**Correção aplicada:** citação adicionada à seção 4.2 de `ponderada-s03-bridge-junk-scd.md`, fortalecendo um argumento que já estava correto.

---

## O que mudou, em uma linha

A bridge table deixou de parecer uma relação observada e passou a premissa assumida e declarada como tal logo na abertura; a junk dimension perdeu a razão de existir como tabela própria e virou um atributo redistribuído (`camada_visibilidade` em `dim_perfil_acesso`) mais um flag direto no fato; a justificativa de SCD1 do acervo trocou uma citação errada (P22) por uma ausência honesta de pergunta numerada; e a escolha de SCD2 do indicador saiu desta revisão mais forte, não mais fraca, depois de duas tentativas de derrubá-la.

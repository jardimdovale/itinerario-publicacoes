# Histórico de alterações — Itinerário de Publicações

Todas as mudanças relevantes no `index.html` (e nos demais arquivos do projeto) devem ser registradas aqui **antes** de abrir o Pull Request. Formato: mais recente no topo.

Ao abrir um PR, inclua no título ou na descrição a referência da entrada correspondente deste arquivo (ex.: "Ref: Não versionado — 2026-08").

---

## [Não versionado] — 2026-12-17
### Adicionado
- **Gerenciar acesso** virou um painel do administrador (Erico): mostra **todas as pessoas com acesso**, quem está **aguardando liberação** (já tem login e tentou entrar) e o **último acesso** de cada uma.
- **Permissões por pessoa**, seguindo as opções do Menu: Marcar entregas e editar, Adicionar publicador, Remover publicador, Editar Pedidos Especiais, Imprimir, Exportar dados, Importar dados e Restaurar planilha original. Sem nenhuma marcada, a pessoa só **visualiza**. As mudanças valem na hora, sem a pessoa precisar sair e entrar.
- Botões **Liberar / Bloquear / Remover** para cada pessoa, e permissões já escolhidas ao **criar um novo acesso**.
- Tela **"Aguardando liberação"** / **"Acesso bloqueado"** para quem tem login mas não foi liberado.
### Alterado
- Quem não tem permissão para uma ação não vê a opção no Menu (e o site também bloqueia a ação se ela for tentada).
- **Virada de ano**: o filtro "Ano" abre sempre no ano atual (a partir de 01/01/2027, abre em 2027). Se o site estiver aberto na virada, ele passa sozinho para o ano novo.
### Atenção
- Depois desta atualização, **cada pessoa (exceto o administrador) precisa ser liberada uma vez** em Gerenciar acesso → "Aguardando liberação".
### Observação técnica
- Novos documentos no Firestore: `itinerario/acessos` (permissões) e `itinerario/logins` (último login). Regras de segurança recomendadas no `README.md`.

## [Não versionado] — 2026-12-03
### Adicionado
- **Ano 2027** no filtro "Ano", com a mesma lista de publicadores de 2026 (grupos e tipos de publicação), **exceto os Cancelados**. As marcações de entrega de 2027 começam zeradas. A partir de agora o próximo ano abre sozinho em dezembro, copiando a lista do ano anterior sem os cancelados.
- **Remover publicador** no Menu: escolhe o publicador e se a remoção vale **só para o ano selecionado** (os outros anos ficam intactos) ou **para todos os anos** (apaga também o histórico).
- Opção **"Cancelados"** dentro do filtro "Todos os grupos".
### Alterado
- O **✕** no fim da linha agora remove o publicador **apenas do ano selecionado** (antes apagava de todos os anos).
- "Cancelado" passa a valer **por ano**: cancelar alguém em 2026 não afeta 2027.
- **Tipo de publicação** (Sentinela, Sentinela Letra G., Apostila) também passa a valer **por ano**: trocar o tipo em 2027 não altera o registro de 2026. Um ano novo começa com os mesmos tipos do ano anterior.
- Botões **Expandir tudo / Recolher tudo / Restaurar planilha original** movidos para uma faixa própria abaixo dos filtros, com a mesma altura dos filtros.
- Filtro de um grupo específico (ex.: "Orebe") não mostra mais os cancelados daquele grupo — eles aparecem só em "Cancelados".
### Corrigido
- No celular deitado, marcar um mês (ex.: Nov) fazia a tabela voltar para Jan. Agora o carimbo é atualizado no lugar e a rolagem horizontal é mantida.
### Observação técnica
- Novos campos por publicador: `anos` (anos em que está na lista), `canceladoPorAno` e `tiposPorAno`. Dados antigos são migrados automaticamente na primeira leitura (`cancelado: true` → cancelado em 2026; tipos atuais copiados para cada ano em que o publicador está).

## [Não versionado] — 2026-09-12
### Adicionado
- **Controle por ano** nas entregas de Sentinela (mensal) e Apostila (bimestral): novo filtro "Ano" na barra de Publicações. Ao virar o ano civil, o site passa a mostrar automaticamente o ano novo com tudo zerado, sem apagar o histórico dos anos anteriores (dá pra voltar e conferir anos passados pelo próprio filtro).
- Seção **"Cancelados"** própria, sempre ao final da página: assim que o carimbo "Cancelado" de um publicador é marcado, ele sai do card do grupo original e passa a aparecer nessa seção separada. Se desmarcar, volta automaticamente para o grupo de origem.
### Removido
- Campo de busca por texto ("Buscar por nome ou grupo…") na aba Publicações — os filtros de Grupo e Publicador já cobrem essa necessidade.
### Observação técnica
- Dados existentes (formato antigo `meses`/`mesesMensal`, sem ano) são migrados automaticamente para o novo formato por ano (`mesesPorAno`/`mesesMensalPorAno`) na primeira leitura, atribuídos ao ano de 2026 — nada se perde.

## [Não versionado] — 2026-08-13 (tarde)
### Alterado
- Barras de progresso (Sentinela — entrega mensal / Apostila — entrega bimestral) trocadas de lista empilhada (uma barra por linha) para **grid compacto** de blocos lado a lado — reduz de ~18 linhas para 2–3 linhas de altura, mantendo a mesma informação.

## [Não versionado] — 2026-08-13
### Adicionado
- Coluna **Status** (🟡 Pendente / 🟢 Entregue) na aba Pedidos Especiais, calculada automaticamente a partir da Data de entrega.
- Nome do publicador **fixo** ao rolar a tabela horizontalmente (`position: sticky`).
### Alterado
- Cabeçalho (hero) mais compacto: menos padding, títulos e cards de estatística menores.
### Removido
- Tentativa de cabeçalho de tabela fixo verticalmente — descartada após teste real mostrar incompatibilidade com a rolagem horizontal por grupo (limitação de CSS, não de implementação).

## [Não versionado] — 2026-08 (mais cedo)
### Alterado
- **Sentinela / Sentinela Letra G.**: controle passou de bimestral para **mensal** (Jan–Dez).
- **Apostila**: mantido o controle **bimestral** (Jan-Fev, Mar-Abr...), agora em bloco separado na tabela.
- Barra de progresso duplicada: uma para entrega mensal (Sentinela), outra para bimestral (Apostila), calculadas apenas sobre quem recebe cada publicação.
### Adicionado
- Filtro por **Publicador** na barra de busca (além dos já existentes de Grupo e Tipo de publicação).
- Rolagem horizontal na tabela (ficou mais larga com as 12 colunas mensais).

## [Não versionado] — 2026-07 (final do mês)
### Adicionado
- Aba **"Pedidos Especiais"**, com tabela própria: Publicador, Tipo de publicação (combo: Índice das Publicações da Torre de Vigia / Examine as Escrituras Diariamente — 2027 / idem Letras Grandes), Data solicitação, Data entrega.
- Dashboard de métricas específico da aba Pedidos Especiais (total, por tipo, aguardando entrega).
- Menu compacto (☰) no canto superior esquerdo, reunindo Imprimir, Importar/Exportar dados, Adicionar publicador, Gerenciar acesso e Sair.
### Alterado
- Reordenação dos itens do menu e textos do cabeçalho.
- Divisores visuais entre blocos de colunas (Publicador | Tipo de publicação | Bimestre/Mês).

## [Não versionado] — 2026-07 (meio do mês)
### Adicionado
- **Login com e-mail e senha** (Firebase Authentication), com "Esqueci minha senha" e opção de mostrar/ocultar senha.
- Painel **"Gerenciar acesso"** dentro do próprio site, para criar login de novas pessoas sem precisar abrir o console do Firebase.
### Alterado
- Regras do Firestore atualizadas para exigir autenticação (`allow read, write: if request.auth != null`).

## [Não versionado] — 2026-07 (início)
### Adicionado
- Versão inicial do site (`index.html`), convertendo a planilha do Google em página interativa.
- Sincronização em tempo real via Firebase Firestore (todos os dispositivos logados veem as mesmas marcações).
- Estrutura de dados migrada das duas abas da planilha original (Sentinela e Apostila) para um único modelo por publicador.
- Checkboxes (carimbos) no lugar do "1" da planilha, agrupamento por grupo com expandir/recolher, painel de estatísticas, exportar/importar backup em JSON, impressão.

---

## Como registrar uma nova alteração
1. Antes de subir o arquivo atualizado, adicione uma entrada no topo deste arquivo (pode usar `[Não versionado] — AAAA-MM-DD`).
2. Liste em **Adicionado / Alterado / Removido / Corrigido** o que mudou, em linguagem simples.
3. Só então abra o Pull Request (veja o passo a passo no `README.md`).

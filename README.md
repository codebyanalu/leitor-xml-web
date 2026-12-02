# GCON/SIAN — Leitor NF-e / NFS-e / CT-e (Web)

Processador de XML e PDF de notas fiscais brasileiras **100% no navegador**. Sem servidor, sem instalação — único arquivo HTML. Hospedável no GitHub Pages.

## Source code

O que é versionado:

| Arquivo | O que é |
|---|---|
| `index.html` | o aplicativo inteiro (arquivo único, CSS + JS embutidos) |
| `painel-gerencial.html` | painel do estado do projeto, mesma linguagem visual do app |
| `README.md` | este arquivo |
| `testes/` | as quatro suítes de gate (ver [Testes](#testes)) |
| `.github/workflows/` | integração contínua e publicação (ver [CI/CD](#cicd-no-github)) |

O que **não** é versionado (continua na máquina, sai do índice do git):

| Grupo | Motivo |
|---|---|
| `amostras/`, `testes/verdade.json`, `testes/chaves-verdade.json`, `testes/montar-verdade.mjs` | PDFs e XMLs reais da cliente |
| `testes/node_modules/`, `testes/saidas/`, `*.traineddata`, `por.traineddata` | artefatos baixados / saída da bancada |
| `previews/`, `screenshots/` | mockups locais |
| `painel-estado.json` | estado do painel, gerado no navegador |

A lista completa e comentada está no `.gitignore`. O `git rm --cached` mantém tudo funcionando na máquina; o conteúdo continua no histórico, que é inofensivo (nenhum dado fiscal nele).

## Como usar

Abra `index.html` no navegador ou acesse via GitHub Pages.

A versão do sistema (hoje **3.0**) aparece no rodapé de todas as telas e vem de uma constante só, `APP_VERSAO`, no `index.html`.

## Funcionalidades

- **Importação XML**: arraste múltiplos XMLs — detecção automática NF-e (55), NFS-e (CompNFe / Nacional), CT-e (57) e CT-e OS (67)
- **Leitura PDF**: extrai chave 44 (DV válido **e estrutura de chave**), número/série da chave, CNPJs validados, datas, valores totais e emitente — **garantia de CNPJ + número da nota** (chave 44 → texto → OCR de reforço quando faltar um dos dois) — **agora suporta PDFs imagens (OCR via Tesseract.js)** — tabela limpa em tela cheia
- **Separar PDF**: divide PDF por nota (auto/página) com File System Access API + ZIP fallback — **nomeia pelo número da nota mesmo quando ele só aparece a partir da 2ª página**, e pede confirmação explícita acima de 150 páginas ou 200 MB
- **Consultar CNPJ**: aba Ferramentas → consulta `publica.cnpj.ws` (grátis, CORS). A ficha abre com quatro caixas — situação (verde quando ativa, vermelha nas demais), contribuinte de ICMS, Simples/MEI e porte com o capital — e segue com as inscrições estaduais por UF (situação e a data em que cada uma foi vista), os dados da empresa (natureza jurídica, início, motivo da situação, situação especial, qualificação do responsável, endereço com CEP, município com IBGE, telefones, fax, e-mail, CNAE principal) e, ao abrir, sócios em tabela (com representante legal) e atividades secundárias; valores em reais, datas dd/mm/aaaa. **O contribuinte de ICMS vem do cadastro público** (Sintegra, via publica.cnpj.ws): "Sim" quando há inscrição estadual ativa, "Não" quando só há inativas e "Sem dado" quando o cadastro não traz inscrição — que não prova que a empresa não é contribuinte. **Não é validação na SEFAZ**: o sistema não usa certificado digital, e a ficha diz isso num quadro "De onde vêm estes dados", junto com a data da base pública da Receita (dados abertos, mensal) e o link do Sintegra. O lote ganha "Contribuinte ICMS", "IE ativas" e a data da base no fim da exportação, cada linha com a fonte, e o XLSX traz a aba "Fonte dos dados" com o mesmo aviso. Cache local de 30 dias, marcado na ficha
- **Consulta em Lote**: importa XLSX/CSV com coluna `CNPJ` e consulta **3 por minuto** (20 s entre uma e outra), com cache automático de 30 dias, barra de progresso, ETA, log por linha, painel de cota do navegador e exportação do resultado (CSV ou XLSX). Inclui um gerador de planilha modelo. O CSV neutraliza injeção de fórmula (um nome que comece com `=`, `+`, `-` ou `@` é prefixado com `'`)
- **Painel gerencial**: `painel-gerencial.html` mostra o estado do projeto — o que foi entregue, o que os gates provam, o que depende de decisão de quem contrata, e onde o leitor roda. Aceita salvar/carregar um `painel-estado.json` pelo próprio navegador (sem servidor); no GitHub Pages o arquivo não é publicado, então a leitura automática é desabilitada e o caminho é o seletor de arquivo
- **Veículo novo (veicProd)**: o item de NF-e de veículo traz chassi, série, motor, cor, combustível, ano, potência, pesos e os demais campos do grupo `veicProd`. O chassi aparece na linha do produto; o detalhe do item tem a seção "Veículo novo" com a descrição dos códigos; a exportação ganha 24 colunas `Veic_*` no fim (as 93 anteriores não mudam de posição) e a busca geral pelo chassi traz a nota do veículo, com todos os itens no DANFE
- **Informações adicionais do item (infAdProd)**: o texto aparece no item aberto (painel lateral do DANFE, bloco "Produto", em "Inf. adicionais do item"). O campo é lido de `<det>`, onde o leiaute o coloca; antes era procurado dentro de `<prod>` e a coluna `infAdProd` da exportação saía sempre vazia. A busca geral também passa a encontrar esse texto
- **Visualização NF-e**: cards por nota; a NF-e aberta mostra o DANFE (ver abaixo); a NFS-e e o CT-e têm telas próprias (ver **NFS-e (Serviço)** e **CT-e (Transporte)**)
- **NFS-e (Serviço)**: lê a NFS-e Nacional inteira (NFS-e e DPS: identificação, substituição, serviço com a discriminação completa, valores, descontos e deduções, ISS com incidência, imunidade, suspensão e benefício, PIS/COFINS com CST e alíquotas, retenções federais, IBS/CBS com o CST e o `cClassTrib` lidos no leiaute antigo e no da NT 009 v1.01, tributos aproximados, prestador, tomador, intermediário e informações complementares) e o CompNFe, que ganha os campos da DPS quando a traz. A aba mostra uma linha por NFS-e (número, emissão, competência, prestador, tomador, serviço, valor, ISS e alíquota, retenção, retenções federais, líquido e situação); clicar abre o painel lateral, igual ao do CT-e, com a tabela de tributos (ISS, PIS, COFINS, CSLL, IRRF, INSS, IBS UF, IBS município e CBS, com CST, base, alíquota, valor e detalhes) e as listas da nota — o que não veio no XML sai 0,00 ou —, e os códigos do leiaute saem por extenso. ↑ ↓ e os botões do painel passam de nota; `Esc` ou um clique fora fecham (o clique fora deixa o foco onde se clicou, como no campo de busca). A conferência de valores só aparece a pedido, no botão "Conferir valores": salto de numeração por prestador, líquido que não fecha com serviço − descontos − retenções, alíquota de ISS fora de 2% a 5%, prestador ME/EPP do Simples com PIS/COFINS/CSLL retidos, competência em mês diferente da emissão, NFS-e substituída importada junto com a substituta e ISS retido pelo tomador devido fora do município do prestador. O salto de numeração é contado por prestador e por formato (CompNFe municipal e NFS-e Nacional são séries diferentes), e a conta do líquido só é feita quando o XML declara o líquido (`vLiq`) e traz a DPS. Em tela de até 900px o painel ocupa a tela inteira e funciona como janela modal: menu lateral, barra do topo e o resto da aba ficam fora do alcance do teclado até ele fechar
- **Visualização NF-e em formato DANFE**: a nota aberta é um DANFE completo com todos os campos que o leitor tem (os da exportação) — o que não vem no XML aparece como 0,00 (valor) ou — (texto). A tabela de produtos segue o padrão DANFE, com IBS e CBS a mais. Clicar no item abre um painel lateral, à direita, com os impostos padronizados (uma linha por imposto: CST, base, alíquota, valor e detalhes), os demais campos do produto, o financeiro do item e o veículo novo; ↑ ↓ trocam de item, e `Esc` ou um clique fora do painel (e fora das linhas de produto) fecham. Os dados adicionais ficam no fim. O corpo da nota só é desenhado ao abri-la (centenas de notas ou notas de muitos itens não pesam na lista)
- **DANFE: totais oficiais**: as caixas do "Cálculo do imposto" vêm do grupo `<total>` do XML (`ICMSTot`: base e valor do ICMS, ICMS desonerado, FCP, base e valor do ST, FCP ST e FCP ST retido, produtos, frete, seguro, desconto, II, IPI, IPI devolvido, PIS, COFINS, outras despesas, valor da nota e tributos aproximados; `IBSCBSTot`: base, IBS UF, IBS município, IBS e CBS; e o `vNFTot`, filho direto de `<total>`, na caixa "Total com IBS/CBS (vNFTot)", que fica 0,00 em cinza quando o XML não o traz — nada é calculado no lugar dele). A soma dos itens vira conferência, com as regras da SEFAZ: o valor dos produtos soma só os itens com `indTot`=1, e PIS e COFINS somam só o grupo próprio do item (o PIS/COFINS ST fica fora, como no `ICMSTot`; a exportação não muda). A conferência é opcional: fica atrás do botão discreto "Conferir valores (N)", logo abaixo das caixas, fechada até a pessoa pedir (N é quantos totais diferem). Aberta, quando um total difere da soma em mais de 1 centavo, uma linha diz qual e quanto ("Soma dos itens difere do total do XML: …"). Nota sem o grupo `<total>` mostra a soma dos itens com o rótulo "(soma dos itens)" e não tem conferência. ICMS do substituto, monofásico e efetivo seguem como soma dos itens. A busca geral do topo espera uma pausa curta na digitação e só escolhe quais notas aparecem; o DANFE e os totais são sempre da nota inteira
- **DANFE: conferência IBS/CBS**: dentro do mesmo quadro de "Conferir valores" (fechado por padrão), seção própria com o valor da nota (`vNF`) ao lado do total com IBS/CBS (`vNFTot`), o total do XML (`IBSCBSTot`) de base, IBS UF, IBS município, IBS e CBS contra a soma dos itens ("confere"; "confere (diferença de 0,01)" dentro da tolerância de 1 centavo; ou "XML maior em …"/"XML menor em …"), e os itens agrupados por CST + `cClassTrib` com base, IBS UF, IBS município e CBS; quando o item traz redução (`gRed`), a alíquota mostrada é a efetiva, marcada como tal, e a coluna "Redução" traz o percentual. O leitor não calcula imposto: mostra o que está no arquivo
- **DANFE: busca e páginas nos produtos**: campo "Buscar item" acima da tabela (código, descrição, NCM com ou sem pontos e CFOP; sem acento e sem diferença de maiúscula; todos os termos têm de aparecer; termo só de "." ou "-" é ignorado), com a faixa "itens X–Y de N (filtrados de M)" ao lado, e abaixo da tabela itens por página 25/50/100/Todos (padrão 50) e os botões de página. Buscar, trocar de página ou de tamanho redesenha só a tabela e o paginador: o campo de busca não perde o cursor e a faixa só é anunciada quando muda. O item aberto continua aberto ao trocar de página ou de busca (é identificado pela posição da linha na nota); ↑ ↓ e anterior/próximo do painel andam na página visível; depois de "›" ou "‹" o foco fica no botão. O total dos itens no rodapé da tabela é sempre o da nota inteira (durante a busca o rótulo diz "nota inteira")
- **NF-e: notas técnicas que entram em produção em 14/12/2026**: o leitor lê o valor líquido do item (`vUnComLiq`, `vProdLiq`) e o total do valor líquido dos produtos (`vProdLiqTot`, NT 2026.008), o ICMS previsto de pagamento antecipado (`vICMSPrevisto`), o regime do IBS/CBS do emitente (`tpRegimeIBSCBS`), a atividade no Simples (`cAtivSN`) e o IBS/CBS do Simples por item e no total (`gTribSN`, NT 2026.005) e o vínculo da nota com o pagamento (`gPgtoVinc`: número, meio, ID da transação, CNPJ do recebedor e CNPJ raiz do PSP, NT 2026.006). Na DANFE e no painel do item, cada campo aparece só quando o XML o traz; o ICMS previsto (coluna `ICMS_Previsto`, o mesmo nome do CT-e) e o IBS/CBS do Simples não somam no "Total de impostos do item". A exportação ganha 13 colunas no fim (de `vUnComLiq` a `Pgto_Vinculado`, este com um vínculo por ";"; um "|" ou ";" de dentro de um valor vira "/"); as 117 anteriores não mudam, e no XML antigo as novas saem vazias. Os códigos (meio de pagamento, regime, atividade) saem como estão no XML
- **DANFE: campos lidos só para a tela** (fora das 130 colunas da exportação): protocolo e data de autorização (no quadro da chave), finalidade, destino, consumidor final e presença, endereço/CEP/telefone/regime (CRT) do emitente, endereço/CEP/e-mail/indicador de IE do destinatário, "Fatura / duplicatas" (fatura com valores e um quadro por duplicata), "Pagamento" (forma por extenso, valor e troco), "Transportador / volumes transportados" (nome, frete por conta, código ANTT, placa e UF, CNPJ/CPF, endereço, município, UF, IE e um quadro por volume com quantidade, espécie, marca, numeração e pesos) e as informações de interesse do fisco nos dados adicionais. O que não vem no XML sai — ou 0,00, em cinza, como o resto do DANFE
- **CT-e (Transporte)**: lê o CT-e modelo 57 (leiaute 4.00) inteiro — partes, valores e componentes, ICMS com alíquota e base (inclusive ST retido e partilha com a UF de destino), IBS/CBS, carga, documentos vinculados, modal rodoviário, veículos novos, cobrança, observações e autorização. A aba mostra uma linha por CT-e (rota, carga/chassi, frete, CST, alíquota, ICMS, valor da carga e quantas NF-e vinculadas foram carregadas); clicar abre um painel lateral largo, quase até o meio da tela, com todos os grupos — o que não veio no XML aparece como "não consta no XML". `Esc` ou um clique fora fecham (o clique fora deixa o foco onde se clicou, como no campo de busca); ↑ ↓ e os botões "◂ anterior" e "próximo ▸" do cabeçalho passam de CT-e — com o foco numa linha da lista, as setas levam o foco à linha nova —, andando só pelos CT-e à mostra na busca (desabilitados no primeiro e no último). Abrir e trocar de CT-e mexem só no painel: a tabela não é redesenhada, e a linha clicada, a rolagem e o foco ficam onde estavam. Em tela de até 900px o painel ocupa a tela inteira e funciona como janela modal, como o da NFS-e. Acima da lista, o botão discreto "Conferir valores (N)" abre, só a pedido, o quadro "Para conferir", que aponta NF-e vinculadas que não foram carregadas, saltos na numeração, remetente igual à transportadora, chassi ou NF-e em mais de um CT-e e CT-e sem autorização. O mesmo CT-e importado duas vezes entra uma vez só
- **CT-e OS (modelo 67)**: o CT-e de outros serviços (transporte de pessoas, de valores e excesso de bagagem; leiaute 4.00, raiz `cteOSProc`/`CTeOS` ou `mod` 67 no `ide`) entra na mesma aba, na mesma lista e no mesmo painel do CT-e. Na lista, a linha diz "CT-e OS" ao lado da série, a coluna "Carga / chassi" mostra a descrição do serviço e a placa do veículo, o valor da carga sai "—" e a coluna das NF-e conta os documentos referenciados. No painel, saem remetente, destinatário, expedidor, recebedor, carga, NF-e vinculadas, documentos anteriores, modal rodoviário do 57 e veículos novos, e entram o tomador do serviço (grupo `toma`), serviço (descrição e quantidade), percurso (UF de início, de passagem e de fim), documentos referenciados (número, série, subsérie, emissão e valor, ou a chave do BP-e), modal rodoviário OS (TAF, registro estadual, placa, RENAVAM, UF e proprietário do veículo, fretamento e data da viagem), seguro, GTV-e (quando vem), tributos federais (`infTribFed`) e os autorizados a obter o XML (estes também no CT-e 57); na identificação, o código do tomador e a retirada dão lugar ao CT-e cancelado referenciado. No quadro "Para conferir", a conta de NF-e vinculadas não vale para o CT-e OS e a numeração do modelo 67 é conferida à parte da do 57. A exportação ganha 29 colunas no fim (de `Tipo_Documento` a `ICMS_Previsto`); no CT-e 57 ficam vazias as que só o modelo 67 tem: `Tipo_Documento`, as do tomador (quando ele é "outros"), `Autorizados_XML`, `Valor_Prestacao_Liquido` (`vTPrestLiq`) e `ICMS_Previsto` (`vICMSPrevisto`, do grupo de ICMS previsto para pagamento antecipado) valem para os dois. O painel mostra o valor líquido da prestação, o ICMS previsto e os autorizados a obter o XML nos dois modelos; a busca acha o CT-e OS também pelo serviço, placa, proprietário, documento referenciado e chaves do BP-e e da GTV-e; o contador do lote soma os documentos referenciados; no aviso de CT-e sem autorização o número do CT-e OS vem marcado "(OS)"
- **Dashboard**: KPIs + 6 gráficos Chart.js
- **Exportação**: CSV e XLSX completos (40 colunas PDF, 130 NF-e, 121 NFS-e, 90 CT-e — uma linha por CT-e, com as chaves vinculadas juntadas, e as 29 colunas do CT-e OS depois das 61 primeiras, que têm posição fixa; as 65 colunas novas da NFS-e vêm depois das 56 anteriores, que não mudam de posição)
- **NFS-e: colunas antigas com conteúdo corrigido**: `Valor_Bruto` é o valor do serviço (`vServ`), e por isso o KPI "Valor Serviços" do dashboard soma o serviço; `Valor_INSS` lê a contribuição previdenciária retida (`vRetCP`); `Cod_Servico_Mun` traz o código de tributação municipal (`cTribMun`); `UF_Tomador` sai do prefixo IBGE do `cMun` do tomador; `Mun_Tomador` é o município do endereço do tomador, não o local da prestação; `Chave_NFSe` vem sem espaços; `BC_ISS` fica vazia quando o XML não traz a base (nota imune, exportação, não incidência)
- **Busca**: filtro por texto/CNPJ/confiança
- **Interface**: tema claro/escuro persistente, breadcrumb de navegação, ícones SVG vetoriais (zero emoji) e layout responsivo (desktop/tablet/mobile)
- **Menu lateral recolhível**: o botão no topo da sidebar reduz o menu a uma barra de 64px de ícones e volta a 240px; a escolha fica salva no navegador (`gcon-sidebar-v1`) e acompanha entre abas abertas. No celular o menu já é uma barra de ícones e o botão não aparece. `Esc` expande um menu recolhido, sem roubar a tecla de quem está digitando. Na barra estreita a marca some por inteiro e o nome de cada aba vem do `title` — **nada aparece ao lado da barra** (nenhum balão, nenhum card), e a largura do menu é 100% do que sobra da tela; o nome completo do sistema continua escrito no caminho de navegação, no topo
- **Telas sem inventário**: contador de produtos/serviços/XMLs só aparece quando tem valor, o aviso de privacidade do CNPJ fica recolhido em uma linha, a busca do leitor de PDF só existe depois do primeiro PDF e o Dashboard sem documento mostra um estado vazio em vez de KPIs zerados

## Privacidade

Todo o processamento acontece **no navegador**. Nada é enviado a servidor algum por este sistema: os XMLs e PDFs nunca saem da máquina. As únicas requisições externas são (1) as CDNs das bibliotecas e (2) a consulta de CNPJ ao `publica.cnpj.ws`, que recebe apenas o CNPJ digitado. Os resultados de CNPJ ficam em `localStorage` **por 30 dias** e podem ser apagados a qualquer momento pelo botão "Limpar cache" (Ferramentas → Consultar CNPJ). O cache usa o namespace versionado `cnpj_v2_`; as entradas do namespace antigo `cnpj_` são expurgadas no boot, porque uma versão anterior gravava a resposta da API sem escapar.

### Dado de arquivo de terceiro no DOM

XML e PDF são entrada de terceiro: o conteúdo do arquivo aparece na tela, e um arquivo forjado com `"><img src=x onerror=…>` no campo CNPJ executaria script no navegador de quem abriu. A regra é **escape no render, não na fronteira** — o dado é escapado onde vira HTML, e não onde foi lido. Assim o invariante é garantido pelo código e não por "qual versão gravou isto".

| Onde | O que é |
|---|---|
| `ESC()` / `esc()` | o escape: `&` `<` `>` `"` `'` |
| `escProfundo()` | o render do resultado do CNPJ aplica na árvore inteira |
| `celVazia()` | célula da tabela do PDF, com o `title` do tooltip |
| `cnpjCell()` | CNPJ da tabela do PDF |
| `fmtCNPJ()` | reformata **e escapa** |
| `fmtChave()` | só escapa (a chave sai junta, sem blocos) |
| `dataBr()` | trunca a data **e escapa** — truncar não impede o ataque (ver abaixo) |
| `dnfVal()` | toda célula do DANFE (tabela de itens, impostos, produto, financeiro, veículo) — valor, percentual, quantidade, código com descrição e texto |
| `nfeDanfe()` / `dnfItemAberto()` / `dnfPainel()` / `renderNFE()` / `renderNFSe()` | o card da nota inteiro, campo a campo |

**Por que `onclick` inline com o dado dentro é proibido.** Um CNPJ em `onclick="abrirConsultaCNPJ('…')"` cai num contexto de JavaScript, e o escape de HTML não protege lá: uma aspa simples sobrevive ao `esc` e fecha o argumento da chamada. Por isso o link da tabela do PDF usa `data-cnpj` com `esc()` mais um `addEventListener` — o mesmo padrão dos botões `.pdfiso-debug` e `.pdfiso-copy` ao lado.

Um `<option>` é um caso que passa despercebido: `value="${esc(c)}"` escapado e `>${c}` cru na mesma linha. O atributo está protegido e o texto não — e o texto é o que o usuário lê.

**Truncar não é escapar.** `${dataBr(n.Data_Emissao)}` cortava a string em 10 caracteres e devolvia o resto cru — e `"><img src=x onerror=…>` truncado nos 10 primeiros ainda abre uma tag (`"><img src`). É por isso que `dataBr` escapa depois de truncar, e que nos campos com `.slice()` o `esc` fica **dentro** do slice: cortar depois de escapar deixaria `&l` sozinho, lixo visível na tela.

**Por que o gate 15 cruza fonte e execução, e por que mede forma.** Um gate que lê `${n.Nome_Emitente}` e exige `esc` passa verde com o payload vivo se o `esc` estiver no lugar errado — foi exatamente o defeito do `<option>` acima. Mas o outro extremo também falha: um gate que só executa com uma **fixture escrita à mão** é lista com buraco, e campo novo entra no render sem entrar no fixture. Por isso o grupo 15 faz as duas coisas — tira a lista de campos do **fonte** dos quatro renders (um campo novo entra no fixture sozinho) e **executa** `renderNFE` e `renderNFSe` com o script real e um stub de DOM.

O que se compara é a **forma** do HTML, não o token do payload: o render com payload tem que ter a mesma contagem de tags do render com valor benigno, nenhum handler em posição de atributo e nenhum `<script>`. Medir só `<img>` mede o payload em vez de medir a falha — `<svg onload>`, `<a href=javascript:>`, `<script>` e `<iframe>` são o mesmo ataque com outra forma, e os quatro são exercitados nos **dois** renders. Antes das correções o grupo mediava **40 tags no card de NF-e e 34 no de NFS-e**; hoje, mutar qualquer `esc` de campo dos quatro renders para o estado cru reprova, e um campo novo lido cru reprova as asserções de forma. A cobertura por construção vale sob uma condição explícita: o universo sai de `p.X`/`n.X`/`g.X` no fonte — um destructuring (`const {X}=n`) tiraria o literal do fonte, e por isso a derivação tem gate própria.

### Nenhum dado fiscal da cliente no repositório

Três camadas no gate anti-vazamento da regressão, porque nenhuma sozinha fecha o problema. Dado fiscal não é só o que identifica a empresa: é o que identifica a **operação**.

| Gate | Como decide | O que fecha |
|---|---|---|
| **2.A — cruzamento com o gabarito, por formato** | cruza CNPJ (mascarado e cru), chave 44 e protocolo 15 dos **arquivos versionados** contra `verdade.json` | dado com formato reconhecível, até em arquivo que o gate antigo não visitava |
| **2.B — CNPJ de DV válido x sintético declarado** | todo `\d{14}` (e todo CNPJ alfanumérico) cujo **DV fecha** tem que estar na lista de sintéticos do `regressao.mjs` | dado que **ninguém catalogou**, sem depender do gabarito |
| **2.C — campos sem formato, por valor exato** | compara IE, número de nota, NatOp, município e endereço **caráter a carácter** com o gabarito | o que nenhuma regex plausível pega |

O escopo dos três é `git ls-files` — a lista de publicação é o índice do git, não uma lista escrita à mão.

**Por que existem três.** O 2.A pressupõe que o dado tem formato: CNPJ tem 14 dígitos, chave 44, protocolo 15. IE e número de nota **não têm comprimento próprio** — 8 a 12 e 1 a 9 — e NatOp e endereço são texto livre. Nenhuma regex plausível os pega sem reprovar fixture de teste, e foi por isso que a IE e o número de nota reais passaram três revisões: os gates eram pesados em identificador de empresa e leves em identificador de operação. O 2.C casa por valor exato, o que elimina falso positivo por construção.

O 2.C também cobre o **número de nota dentro do nNF de uma chave** (posições 26-34): um número real que ninguém mais cita continua publicado dentro da chave, e foi assim que ele sobreviveu a uma limpeza que só trocava a ocorrência solta. Números de menos de 4 dígitos ficam de fora por decisão explícita: `108` é o nome do PDF de amostra que o smoke usa para localizar o arquivo, e 3 dígitos não identificam documento nenhum num portão de acesso a repositório.

**Sobre o regex de CNPJ cru.** É `(?<![\d.])\d{14}(?![\d])`. O ponto no *lookbehind* existe para não contar `45.932.889/0002` atravessando a máscara. O ponto no *lookahead* **não** existe, e essa é a decisão: ponto final é o fim natural de uma frase em comentário, e foi assim que o CNPJ real entrou, citado no comentário que explicava a própria regra. Do lado direito, 14 dígitos logo após ponto ou espaço são um CNPJ, não um fragmento de máscara. Nenhum dado real deve ser reescrito aqui nem neste README, nem em comentário de teste — o gate existe para barrar justamente o que alguém copia do vazamento anterior.

**Sem `verdade.json` (clone novo):** o 2.A e o 2.C caem na lista de sintéticos e **não** reprovam o fonte correto — falhar sem gabarito treina a equipe a ignorar a falha. Só o 2.B continua valendo, porque ele não usa o gabarito: decide pela validade do DV contra a lista de sintéticos.

Essa promessa é verificada, não afirmada: os dois ramos do gate leem **uma lista só** (`SINT`), e há um gate de órfão que reprova entrada declarada que não existe no fonte. Duas listas do mesmo conceito era o que fazia `npm test` reprovar no clone (14 valores que o 2.B aceitava) e passar na máquina da autora — uma delas só exigia declaração quando o DV **fecha**, e placeholder como `11.111.111/1111-11` jamais fecha. Para conferir de novo: copie o `git ls-files` para fora e rode `regressao.mjs` lá.

## Design tokens

Todas as cores, raios e sombras vivem como variáveis CSS em `:root` (tema claro) e `:root[data-theme="dark"]` (tema escuro). Para criar um novo tema, basta declarar o mesmo conjunto de variáveis em outro seletor — **nenhum valor de cor deve ser escrito à mão em `<style>` ou em `style=""`**. JS que precisa de cor (Chart.js) lê o token via `getComputedStyle(root).getPropertyValue('--x')`, nunca um literal.

## Funcionalidade Nova: Leitura de PDFs Imagens (OCR)

Graças à integração da biblioteca [Tesseract.js](https://tesseract.projectnap.org/), o GCON/SIAN agora pode ler PDFs escaneados (imagens) usando reconhecimento óptico de caracteres (OCR) 100% no navegador.

- O PDF é renderizado em canvas em alta resolução (escala 3 — `ESC=3`)
- Tesseract.js processa cada página buscando texto em português e inglês
- Os resultados são combinados com os padrões de extração existentes
- Dados extraídos via OCR têm nível de confiança reportado

## Campos PDF extraídos

`chave, chaveValida, serie, numero, CNPJs, datas, valor, Protocolo, NatOp, IE, Endereço/CEP/Mun/UF, Base/Valor ICMS, Valor ST/Produtos/Frete/Seguro/Despesas/IPI/Total, nomePrestador, nomeTomador`

Regra do leitor: **valor ilegível volta vazio, nunca rotulo**. No texto plano do PDF os rótulos e os valores vêm colados na mesma linha, então todo extrator tem uma guarda que rejeita "BAIRRO / DISTRITO CEP …" como endereço e "PROTOCOLO DE AUTORIZAÇÃO DE USO …" como natureza da operação. Dado que não foi lido aparece como vazio e a nota fica marcada na auditoria — valor errado com 99% de confiança é pior que valor faltando.

### Garantia de CNPJ + número da nota

A leitura de PDF só é dada como completa quando **CNPJ e número** foram localizados. Cadência de fallback:

1. **Chave 44** (DV válido **e estrutura de chave**: cUF 11–53, AAMM com ano e mês plausíveis, modelo 55 ou 65) → número nas posições 26-34 e CNPJ do emitente nas posições 7-20 (fonte `chave 44`);
2. **Texto do PDF** → âncoras como "Número da nota", "Nº", "Nº RPS" + CNPJ validado por dígito verificador (fonte `texto`);
3. **OCR de reforço (Tesseract)** → disparado automaticamente quando faltar CNPJ, CNPJ com DV inválido ou número (fonte `OCR`);
4. Se ainda assim faltar, o badge da coluna `Garantia` fica vermelho com "falta CNPJ/número", a célula do dado traz `✗` com descrição para leitor de tela, e um banner no topo da tabela lista os arquivos afetados;
5. Badge **verde** (`✓ CNPJ+Nº`) só quando o emitente está **confirmado** — pela chave de acesso validada ou pelo nome do participante impresso ao lado do mesmo CNPJ. Sem esse segundo sinal o estado é **laranja** (`~ CNPJ+Nº · emissor não confirmado`) e entra no banner: o CNPJ tem DV válido, mas veio do texto do PDF, não da chave. Valor que o leitor não leu aparece como `—` com `title` explicando que existe no PDF e não foi lido sem ambiguidade.

> **Por que a estrutura importa:** o módulo 11 sozinho não identifica a chave. Com o código de barras colado no endereço, o PDF "NF 900000101" forma um bloco de 48 dígitos e **três** janelas de 44 passam no DV — duas com `cUF`/`AAMM` impossíveis. O leitor pegava a primeira: o número saía `500073883` em vez de `900000101`, o CNPJ do emitente virava o do tomador e a garantia ainda afirmava "CNPJ+número OK".

O nome do participante só é aceito quando o **CNPJ impresso ao lado dele** é o mesmo que está sendo nomeado, o que separa a razão social do emitente do destinatário em DANFE de conta de terceiro.

Colunas de auditoria na exportação: `Garantia`, `NumeroOk`, `CNPJ_Ok`, `CNPJ_Fonte`, `Numero_Ancora`, `OCR_Reforco`. CNPJs placeholder (`00.000.000/0000-00`) e trechos das próprias 44 posições da chave são descartados para evitar falso positivo.

### CNPJ alfanumérico (NT 2026.004)

O leitor aceita o CNPJ com letras (já em uso na NFS-e nacional desde 10/08/2026): letra A–Z nas 12 primeiras posições e os 2 DVs sempre numéricos, como `12.ABC.345/01DE-35` (o exemplo público da Receita). O módulo 11 é o mesmo de antes, com cada posição valendo `código do caractere − 48` — para CNPJ só de dígitos a conta não muda. Na chave de 44 a letra só pode aparecer nas posições 7–18 (o CNPJ do emitente), e o DV da chave usa o mesmo valor por caractere. Vale para a validação (`vC`/`vH`), a leitura de PDF e OCR, a decodificação da chave, os formatadores, o CT-e, a consulta ao `publica.cnpj.ws` e a Consulta em Lote. No texto do PDF e na planilha, um CNPJ com letra precisa fechar o DV **e** vir com a máscara completa (`12.ABC.345/01DE-35`); sem máscara, só vale logo depois do rótulo "CNPJ" (PDF) ou ocupando a célula inteira (planilha). O DV de 2 dígitos aprova cerca de 1 em 100 de qualquer sequência de 14 caracteres, e o código de verificação da NFS-e tem exatamente essa forma: sem a regra, ele virava o CNPJ do prestador.

### Lacunas conhecidas do leitor de PDF

| Lacuna | Situação |
|---|---|
| Itens da nota (código, descrição, quantidade, valor unitário, CFOP, NCM, CST) | **não lidos** — o leitor extrai cabeçalho e totais, não as linhas do produto. O caminho XML lê (130 campos); o PDF não |
| Tributos por item (PIS, COFINS, ISS, IBS, CBS, CSRF) | **não lidos** — só base/valor de ICMS, ST e IPI |
| Endereço do destinatário | CNPJ e razão social saem; endereço, CEP, município, UF e IE, não |
| Endereço/nome do emitente no DANFE de layout padrão SEFAZ | voltam **vazios** (o texto chega achatado, com rótulo e valor na mesma linha) — vazio em vez de rótulo errado |
| Campo em branco com valor `0,00` impresso (base ST, valor ST, IPI) | voltam vazios: o alinhamento rótulo↔valor do bloco de impostos não trata campo em branco |

## Testes

Quatro suítes, todas em `testes/`. Três rodam sem browser e sem OCR (fora da bancada); a quarta é o smoke de navegador. Cada uma sai com código diferente de zero quando algo falha, então servem de portão de entrada:

| Comando | O que faz | Depende de `amostras/` |
|---|---|---|
| `node regressao.mjs` | regressão estrutural do `index.html` (~1 s): sintaxe de cada bloco, segurança, CDNs/SRI, acessibilidade, contraste WCAG medido, chave 44, regras do projeto, agrupamento e **nomeação** do separador, módulo de CNPJ executado num `vm`, os extratores do leitor de PDF rodados de verdade (chave com estrutura, rótulo como valor, nome por CNPJ), os **renders de XML executados com payload** (NF-e, as abas NFS-e e CT-e: lista, painel e quadro "Para conferir"; ver [Privacidade](#dado-de-arquivo-de-terceiro-no-dom)), a detecção do CT-e e do CT-e OS, as colunas e o CSV do CT-e, a leitura do CT-e OS (modelo 67) com XML sintético (lista, painel, exportação e o CT-e 57 inalterado por impressão digital), a leitura completa da NFS-e Nacional (com um leitor de XML mínimo no `vm`), os alertas de conferência do CT-e e da NFS-e e o **gate anti-vazamento (2.A/2.B/2.C)**, que também roda **num clone limpo** com o `git ls-files` copiado para fora, sem `verdade.json` (ver [Privacidade](#nenhum-dado-fiscal-da-cliente-no-repositório)) | não |
| `node painel-check.mjs` | prova do `painel-gerencial.html`: roda o script do painel num `vm` com stub de DOM (inclusive o clique que filtra a lista), invariantes estruturais, e roda a regressão para conferir o KPI do painel | não |
| `node rodar.mjs` | bancada de extração: **14 notas reais** (2 emissores, com camada de texto e escaneadas, uma de 4 páginas) contra `verdade.json` — 285 campos com referência, 100% exigido, sai com 1 se não bater. O OCR só roda nos PDFs sem camada de texto, e campo sem valor de referência fica **fora** da conta em vez de virar acerto por construção | **sim** |
| `node smoke.cjs` | smoke de navegador (Edge): 5 breakpoints × 2 temas sem overflow, o ciclo completo da sidebar recolhível (clique, persistência entre recargas, `Esc`, troca de largura, foco visível), as telas vazias sem inventário, **o estado desabilitado renderizado nos 2 temas** (fundo transparente, caixa presente, borda no token certo), a leitura de PDF de ponta a ponta com uma nota real, o CT-e de ponta a ponta com XML sintético (importação, arquivo repetido, quadro "Para conferir", painel no meio da tela em duas colunas, grupos opcionais, texto hostil como texto, `Esc` devolvendo o foco) e `prefers-reduced-motion` | não (a NF 108, opcional) |

A bancada exige que a verdade seja *verificada*, não gerada pelo próprio leitor: `chave`, `numero`, `serie` e `cnpjPrestador` entram porque a chave impressa se auto-verifica em três checks independentes (DV módulo 11 dos 44 dígitos, estrutura `cUF`/`AAMM`/`mod` e DV do CNPJ nas posições 7-20) — um dígito errado no OCR derruba pelo menos um deles. Os demais campos foram lidos na nota, a mão.

### `mutacao.mjs` — a prova de que os gates têm dente

Uma suíte que passa não prova que ela mede alguma coisa: prova que o código está como estava. `mutacao.mjs` roda cada correção **de volta ao estado errado** e exige que algum gate reprove. Sai com 1 se alguma mutação passar — porque um gate que aceita o defeito é pior do que nenhum gate, treina a equipe a confiar nele.

```bash
npm run mutacao          # todas as famílias (~minutos)
npm run mutacao:rapido   # sem os casos caros
node mutacao.mjs render  # só uma família
```

Hoje **todas as famílias morrem**, e há 1 **controle** que passa — o controle é uma mutação *equivalente* (`i++` → `i+=1`) que **não pode** reprovar. Sem ele, o harness aceita a versão que fixa a forma do laço, que é o defeito que o gate do `cnpjsNoTexto` tinha (exigia `i++` no fonte). As famílias: `render` (o `esc` de um campo dos quatro renders, com a lista de sinks derivada do fonte), `conf` (a chave inválida pesando na confiança), `cnpj` (a varredura quadrática e as duas bordas), `privacidade` (um CNPJ real citado em comentário), `clone` (a lista de sintéticos órfã) e `nfse` (o CST e o `cClassTrib` do IBS/CBS da NFS-e lidos fora do filho direto do `trib` do IBS/CBS ou do `gIBSCBS`, apagados depois de lidos ou misturados no CompNFe). O harness ainda roda a regressão num **clone limpo** e confere a promessa de [clone-safety](#nenhum-dado-fiscal-da-cliente-no-repositório).

`--todos` roda a lista inteira de sinks em vez de uma de cada sete, e o número sai no fim da execução — o README não publica contagem que envelhece (a regra que o grupo 15 já aplicou aos gates de célula).

O harness devolve os arquivos ao estado original em **toda** saída, inclusive `Ctrl+C` — um harness que deixa o `index.html` mutado faz o próximo `npm test` medir um fonte que ninguém commitou.

**Ele não entra no `npm test` e não pode rodar em paralelo.** Cada mutação deixa o fonte quebrado em disco por ~1 s enquanto a regressão roda; duas instâncias na mesma máquina (dois terminais, CI com matriz) escrevem no mesmo `index.html`. Rode com a árvore limpa e sem nada mais lendo o arquivo.

Ou, de dentro de `testes/`:

```bash
npm test              # regressao + painel-check + bancada
npm run test:rapido   # só as duas suítes de ~1 s
npm run painel        # só o painel-check
npm run bancada       # só a bancada de extração
npm run smoke         # só o smoke de navegador (precisa de Edge + Playwright)
npm run test:tudo     # as 3 suítes sem browser + o smoke
```

O `smoke` é a única suíte que precisa de browser — o Edge instalado (ou `EDGE_PATH` apontando para ele) e o `playwright-core`, que é **devDependency**: `npm i` já traz. Por isso ela não entra no `npm test`, que roda em qualquer máquina.

**Por que o estado desabilitado está no smoke, e não só na regressão.** A regra `.btn` tem `transition:all .2s`: ao forçar `disabled`, o fundo parte do azul do CTA e chega no transparente em 200 ms. Medir no meio devolve `rgba(26,75,140,0.016)` — alfa 0,016, metade do caminho — e reprova um CSS correto. O gate espera `getAnimations().finished` em vez de dormir um tempo arbitrário. Vale para elemento em aba fechada (`display:none` faz o `getComputedStyle` resolver a folha inteira) e para atributo forçado que o app reabilita em seguida: o `btn-processar` fica habilitado sem PDF escolhido, e isso é CORRETO.

Três versões de harness manual deram "defeito" com a correção certa, e a captura de tela foi o que consentiu. **Gate que mede estado de animação precisa esperar a animação, e harness que diverge da captura perde.**

Se você mantém o pacote num cache fora do repo, aponte uma vez e chame o script:

```bash
export PLAYWRIGHT_PATH="$HOME/.cache/pw/node_modules/playwright-core"   # Linux/mac
$env:PLAYWRIGHT_PATH="$env:TEMP\pw\node_modules\playwright-core"   # Windows
npm run smoke
```

O `smoke` sai com **2** (não 1) e diz o que faltou quando o browser não está disponível. Sem `amostras/`, o bloco de leitura de PDF é pulado com aviso e não conta como falha — em clone novo isso é o esperado.

`painel-check.mjs` e `regressao.mjs` resolvem os caminhos por `__dirname`, então rodam da raiz ou de dentro de `testes/`. Sem `amostras/` e `verdade.json` (ambos gitignored) a bancada sai com "Nenhum PDF em amostras/" e código 1 — é o comportamento esperado em clone novo, não uma falha do gate.

A regressão, ao contrário, tem de **passar** em clone novo, e isso é conferido: o gate anti-vazamento aceita a ausência do gabarito sem reprovar o fonte correto (ver [Privacidade](#nenhum-dado-fiscal-da-cliente-no-repositório)). Uma suíte que só passa na máquina de quem escreveu é um portão que não existe para mais ninguém.

## CI/CD no GitHub

**CI** (`.github/workflows/ci.yml`) roda em todo push e pull request, e também à mão pela aba Actions ("Run workflow"):

| Job | O que confere |
|---|---|
| regressão e painel | `regressao.mjs` (renders, XSS, schema, contraste) e `painel-check.mjs` (o KPI do painel bate com a regressão) |
| mutação | `mutacao.mjs`: cada gate reprova quando o código que ele protege é quebrado de propósito |
| navegador | `smoke.cjs` no Chrome do runner, com o `index.html` de verdade; se falhar, as capturas de tela ficam como artefato por 7 dias |
| segurança | gitleaks no histórico inteiro, lista fechada de arquivos que podem ser versionados e nenhum `console.*` no sistema |

**CD** (`.github/workflows/publicar.yml`) roda a cada push na `main`: repete a regressão e, só com ela verde, publica no GitHub Pages **apenas o `index.html`**. Testes, README e painel continuam no repositório, mas não ficam acessíveis pelo endereço do site. Requer *Settings → Pages → Source = GitHub Actions*.

As actions são fixadas por commit (SHA), não por nome de versão, e os workflows só têm permissão de leitura do código; o de publicação recebe `pages: write` apenas no job que publica.

## Stack

| Tecnologia | Uso |
|---|---|
| JavaScript vanilla | Lógica |
| pdf.js / pdf-lib / jszip | Leitura e separação PDF |
| Chart.js (CDN) | Gráficos |
| SheetJS/xlsx (CDN) | Excel |
| Tesseract.js (CDN) | OCR para PDFs imagem |
| publica.cnpj.ws | Consulta CNPJ |
| Inter via Google Fonts (CDN) | Tipografia (400–800); cai para Segoe UI/system-ui se a CDN falhar |

## Licença

MIT

# Inspecta — Checklist Pré-Turno

Projeto 02 da atividade **TechInova: apps para o chão de fábrica**, da disciplina de Desenvolvimento de Aplicativos Móveis.

O Inspecta é um aplicativo Android em Java para registrar inspeções antes do início do turno. O checklist em papel dificulta o acompanhamento de falhas e a identificação de quem inspecionou cada máquina. No Inspecta, a inspeção fica registrada no Firestore. Quando um item crítico recebe a resposta **Não conforme**, a máquina fica bloqueada até que um supervisor registre a liberação com justificativa.

## Equipe

| Integrante | GitHub |
| --- | --- |
| Miguel Silva Souza | [@MiguelSouza232](https://github.com/MiguelSouza232) |
| Pedro Augusto Marinho | [@au-pedroo](https://github.com/au-pedroo) |
| Vinicius Porcionato | [@ViniciusPorcionato](https://github.com/ViniciusPorcionato) |
| Vitor Piffer Messaggi | [@vitormessaggi](https://github.com/vitormessaggi) |

## Perfis

- **Operador.** Seleciona a máquina pelo catálogo ou QR Code, preenche o checklist, descreve as não conformidades e fotografa a inspeção antes do envio.
- **Supervisor.** Cadastra modelos e máquinas, acompanha o painel diário, consulta o histórico e libera máquinas após registrar a justificativa e confirmar a correção e a segurança.

## Telas do aplicativo

| Login | Checklist | Visão do supervisor |
| --- | --- | --- |
| <img src="1.Documents/prints/login.png" width="230" alt="Tela de login do Inspecta"> | <img src="1.Documents/prints/inspecao.png" width="230" alt="Formulário de inspeção com itens críticos"> | <img src="1.Documents/prints/supervisor.png" width="230" alt="Visão do supervisor com ações de gestão"> |

As capturas mostram as telas do app renderizadas com dados fictícios. Veja também o [vídeo da demonstração no Google Drive](https://drive.google.com/file/d/1xk8R3tXscQJ_nnH-p15mQs_mTnWTQjzQ/view?usp=drivesdk), os [slides da apresentação](1.Documents/Slide%20App%20Inspector.pdf) e o [protótipo](1.Documents/Prototipa%C3%A7%C3%A3o.pdf).

## Recursos

- Modelos de checklist por tipo de máquina, com itens críticos e não críticos, rascunho, publicação e versões anteriores.
- Cadastro de máquinas com código, nome, setor e vínculo a um modelo compartilhado.
- Formulário dinâmico, observação obrigatória para não conformidades e bloqueio persistente por falha crítica.
- Painel diário com Liberada, Bloqueada e Sem inspeção, atualizado em tempo real e com filtro por situação.
- Histórico com operador, data, respostas, observação e justificativa de liberação.
- Cadastro e login por e-mail e senha, sessão persistente, recuperação de senha e saída.
- Leitura de QR pela câmera com ZXing. O conteúdo do QR deve ser o código exato da máquina cadastrada.
- Percentual de itens conformes por setor e mês.

## Fotos de não conformidades

O operador deve tirar uma foto com a câmera para enviar cada inspeção. O aplicativo envia a imagem em JPEG e reduz fotos maiores que 10 MB antes do upload. A foto fica disponível no histórico e na revisão do supervisor. O Cloudinary entrega a imagem por um link acessível a quem o possui.

Crie um preset de upload *Unsigned* para imagens no Cloudinary, com os formatos permitidos e a opção de impedir IDs públicos definidos pelo cliente. Informe o *Cloud name* e o nome do preset nas propriedades do Gradle:

    cloudinaryCloudName= kjmc7znj
    cloudinaryUploadPreset= nuuvem

Para configurar apenas no seu computador, use o arquivo gradle.properties no diretório pessoal do Gradle. Sem esses valores, o aplicativo bloqueia o envio de inspeções. Publique as regras atualizadas de firestore.checklists.rules antes de usar esta versão com o Firebase do projeto. O requisito vale para novos registros e as inspeções antigas continuam disponíveis no histórico.

## Abrir e compilar

1. Abra a pasta `2. APP/Inspecta` no Android Studio.
2. Use JDK 25, conforme `gradle/gradle-daemon-jvm.properties`, e instale o SDK Android 36.
3. Sincronize o Gradle. No aparelho, autorize a câmera ao abrir o leitor de QR ou ao anexar uma foto.
4. Execute em Android 13 ou superior, conforme `minSdk 33`.

Na pasta do aplicativo, os comandos são `gradlew.bat :app:assembleDebug` e `gradlew.bat :app:testDebugUnitTest`.
O APK gerado fica em `app/build/outputs/apk/debug/app-debug.apk`.

## Configurar Firebase

1. No projeto Firebase da equipe, registre um aplicativo Android com o pacote `com.example.inspecta`.
2. Baixe o arquivo de configuração e coloque em `2. APP/Inspecta/app/google-services.json`.
3. Ative o provedor E-mail/senha no Firebase Authentication e crie o banco Cloud Firestore.
4. Publique o conteúdo completo de `2. APP/Inspecta/firestore.checklists.rules` na aba Regras. Esse arquivo contém o serviço completo e é associado por `firebase.json`.
5. Faça o cadastro das contas pelo aplicativo. Cada conta nova recebe `perfil = Pendente`.
6. No console, defina `usuarios/{uid}.perfil` como `Operador` ou `Supervisor`. Somente o console administrativo define o perfil.
7. Informe `nome` no mesmo documento. Teste os dois perfis em aparelhos ou emuladores separados.

Com a CLI do Firebase autenticada, a publicação pode ser feita por `firebase deploy --only firestore:rules --project ID_DO_PROJETO`, dentro de `2. APP/Inspecta`.
A publicação das novas regras ainda precisa ser confirmada no ambiente da equipe.

### Contas de demonstração

| Perfil | E-mail de exemplo |
| --- | --- |
| Operador | `operador@teste.com` |
| Supervisor | `supervisor@teste.com` |

A equipe precisa confirmar as contas ativas e disponibilizar as credenciais de demonstração ao avaliador pelo canal da disciplina.

### Arquivo de configuração no Git

O arquivo `google-services.json` permanece na cópia local usada pelo Android Studio. A regra do `.gitignore` exclui esse arquivo do versionamento.

## Organização dos dados

| Coleção | Conteúdo |
|---|---|
| `usuarios/{uid}` | Nome e perfil definido administrativamente |
| `users/{uid}` | Perfis anteriores, lidos por compatibilidade quando não existe perfil em `usuarios` |
| `checklists/{id}` | Modelo, tipo de máquina, itens, índices críticos e estado de publicação |
| `checklists/{id}/versoes/{id}` | Cópia do modelo antes de uma edição publicada |
| `maquinas/{id}` | Código, nome, setor, tipo e identificador do modelo |
| `inspecoes/{id}` | Máquina, operador, data, respostas, itens do momento da inspeção, falhas e liberação |
| `bloqueiosMaquinas/{id}` | Referência à inspeção crítica que mantém a máquina bloqueada |

Os checklists anteriores continuam representando sua máquina original. Novas máquinas reutilizam um modelo pelo campo `checklistId`. Se um modelo for arquivado, as máquinas cadastradas continuam no catálogo, com o formulário indisponível. Bloqueios antigos continuam no painel até a revisão.

Inspeções antigas preservam os dados disponíveis. Elas não possuíam a lista completa de respostas, por isso o histórico identifica essa limitação e o indicador mensal informa quantas foram excluídas do cálculo.

## Regras de negócio

- Qualquer não conformidade exige observação preenchida. Espaços em branco não atendem à validação.
- Falha crítica abre a inspeção e o bloqueio na mesma transação.
- A liberação exige supervisor, justificativa, confirmação da correção e confirmação da segurança. A inspeção é atualizada e o bloqueio é removido na mesma transação.
- Um bloqueio pendente tem prioridade sobre o registro de inspeção no dia e persiste na virada da data.
- Sem bloqueio, uma máquina inspecionada no dia fica Liberada. Ao iniciar um novo dia sem inspeção, fica Sem inspeção.
- O dia e o mês usam o fuso do aparelho. Os aparelhos de demonstração devem usar o mesmo fuso.
- O indicador é `itens conformes / itens respondidos × 100`, por setor no mês escolhido. Todas as inspeções do período entram no cálculo quando possuem respostas completas.

## Histórias de usuário e critérios de aceite (ES1)

| Requisito | História de usuário | Critérios de aceite |
| --- | --- | --- |
| [C1 · #1](https://github.com/au-pedroo/InspectorAPP/issues/1) | Como supervisor, quero criar modelos por tipo de máquina para reaproveitar os itens de inspeção. | Dado um modelo em edição, quando adiciono um item, então posso classificá-lo como crítico ou não crítico.<br>Dado um modelo publicado, quando duas máquinas são vinculadas a ele, então ambas usam os itens desse modelo. |
| [C2 · #2](https://github.com/au-pedroo/InspectorAPP/issues/2) | Como operador, quero preencher o checklist da máquina para registrar a inspeção do turno. | Dada uma máquina com modelo, quando abro a inspeção, então o formulário exibe os itens correspondentes.<br>Dado um item sem resposta, quando tento enviar, então o app solicita a resposta. |
| [C3 · #3](https://github.com/au-pedroo/InspectorAPP/issues/3) | Como operador, quero descrever a não conformidade para que o supervisor saiba o que deve ser corrigido. | Dado um item não conforme, quando tento enviar sem observação, então o app recusa o envio.<br>Quando preencho a observação, respondo aos itens e anexo a foto, então a inspeção pode ser registrada. |
| [C4 · #4](https://github.com/au-pedroo/InspectorAPP/issues/4) | Como supervisor, quero que uma máquina com falha crítica seja bloqueada e que sua liberação fique registrada. | Dada uma falha crítica, quando o operador envia a inspeção, então a máquina aparece como bloqueada.<br>Dada uma máquina bloqueada, quando registro a justificativa e confirmo a correção e a segurança, então a máquina é liberada e a justificativa fica no histórico. |
| [C5 · #5](https://github.com/au-pedroo/InspectorAPP/issues/5) | Como supervisor, quero acompanhar o estado das máquinas para identificar as que precisam de inspeção ou intervenção. | Dada uma máquina sem inspeção no dia e sem bloqueio, quando abro o painel, então ela aparece como **Sem inspeção**.<br>Dado o painel aberto, quando outro aparelho envia uma inspeção, então o estado é atualizado sem recarregar a tela. |
| [C6 · #6](https://github.com/au-pedroo/InspectorAPP/issues/6) | Como supervisor, quero consultar o histórico por máquina para identificar quem a inspecionou e quando. | Dada uma máquina com inspeções, quando consulto seu histórico, então vejo os registros com operador e data.<br>Dado um registro com liberação, quando abro o detalhe, então vejo a justificativa registrada. |

Consulte também as [histórias e os critérios nas issues](https://github.com/au-pedroo/InspectorAPP/issues?q=is%3Aissue).

## Demonstração

Na gravação, o operador preenche um checklist, marca uma não conformidade, fotografa a inspeção e envia o registro. Também aparecem a revisão da máquina bloqueada, o histórico, o painel do supervisor e o indicador mensal.

1. Abra o painel do supervisor e mostre uma máquina **Sem inspeção**.
2. No aparelho do operador, faça uma inspeção com todos os itens conformes, tire a foto e envie. Confira a mudança para **Liberada**.
3. Em outra máquina, marque um item crítico como **Não conforme** e tente enviar sem observação.
4. Preencha a observação, tire a foto e envie. Confira a mudança para **Bloqueada** no painel.
5. Como supervisor, justifique a liberação, confirme a correção e a segurança e grave a ação.
6. Abra o histórico da máquina e apresente o operador, a data e a justificativa.

## Arquivos da entrega

- [APK de debug](https://github.com/au-pedroo/InspectorAPP/releases/tag/entrega-debug-2026-12-01) para instalação em Android 13 ou superior.
- [Slides da apresentação](1.Documents/Slide%20App%20Inspector.pdf) em PDF.
- [Checklist CORE e núcleo comum](1.Documents/Checklist_CORE_Inspecta.docx) em Word. Esta é a versão da entrega. O PDF na mesma pasta registra a revisão anterior.
- [Vídeo da demonstração](https://drive.google.com/file/d/1xk8R3tXscQJ_nnH-p15mQs_mTnWTQjzQ/view?usp=drivesdk) no Google Drive.

## Organização do trabalho (ES2 e ES3)

- **ES2.** O [quadro do GitHub Projects](https://github.com/users/au-pedroo/projects/2) reúne as colunas **A fazer**, **Fazendo** e **Feito**. As [issues fechadas](https://github.com/au-pedroo/InspectorAPP/issues?q=is%3Aissue+state%3Aclosed) registram as histórias e seus responsáveis.
- **ES3.** O [histórico de pull requests](https://github.com/au-pedroo/InspectorAPP/pulls?q=is%3Apr+state%3Aclosed) inclui PRs aprovados de [Miguel](https://github.com/au-pedroo/InspectorAPP/pull/13), [Pedro](https://github.com/au-pedroo/InspectorAPP/pull/12), [Vinicius](https://github.com/au-pedroo/InspectorAPP/pull/17) e [Vitor](https://github.com/au-pedroo/InspectorAPP/pull/18). O [PR #15](https://github.com/au-pedroo/InspectorAPP/pull/15) foi mesclado sem revisão registrada. O fluxo do projeto prevê branch própria, referência à issue e revisão de outro integrante antes do merge.

## Referências técnicas

- [ZXing Android Embedded](https://github.com/journeyapps/zxing-android-embedded)
- [Condições das regras do Firestore](https://firebase.google.com/docs/firestore/security/rules-conditions)

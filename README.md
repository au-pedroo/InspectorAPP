# InspectorAPP — Inspecta

**Projeto 02 · Checklist Pré-Turno · TechInova**

Antes de operar uma máquina, a equipe precisa conferir proteções, botões de emergência e vazamentos. Em papel, essas verificações podem ser repetidas sem que uma falha tenha consequência. O Inspecta registra a inspeção pré-turno em um aplicativo Android em Java. Uma falha crítica bloqueia a máquina até que um supervisor registre a liberação justificada.

## Integrantes

- [Pedro Augusto](https://github.com/au-pedroo)
- [Miguel Silva Souza](https://github.com/MiguelSouza232)
- [Vitor Messaggi](https://github.com/vitormessaggi)
- [Vinicius Porcionato](https://github.com/ViniciusPorcionato)

## Perfis e funcionalidades

| Perfil | O que pode fazer |
| --- | --- |
| Operador | Escolher a máquina pelo catálogo ou pelo QR Code, responder ao checklist, registrar observação e foto e consultar suas inspeções. |
| Supervisor | Cadastrar máquinas, publicar e versionar modelos por tipo de máquina, acompanhar a situação diária, revisar bloqueios, consultar históricos e acompanhar a conformidade mensal por setor. |

O histórico preserva o operador, a data, os textos e as respostas do momento do envio. O indicador mensal calcula a proporção de respostas conformes no mês e setor selecionados e informa quantos registros antigos sem respostas completas ficaram fora do cálculo.

No cadastro ou no painel de situação, o supervisor pode gerar e salvar em PNG o QR com o código da máquina. O operador pode abrir a inspeção pelo leitor ZXing no menu. Um código desconhecido exibe um aviso e mantém a seleção pela lista.

## Telas do aplicativo

Capturas renderizadas a partir das telas Android com dados fictícios em ambiente de teste.

| Login | Inspeção do operador | Visão do supervisor |
| --- | --- | --- |
| <img src="1.Documents/prints/login.png" width="230" alt="Login do Inspecta"> | <img src="1.Documents/prints/inspecao.png" width="230" alt="Checklist de uma prensa com itens críticos, respostas e campo de observação"> | <img src="1.Documents/prints/supervisor.png" width="230" alt="Visão do supervisor com totais, gestão, situação das máquinas e indicador"> |

Veja também o [protótipo inicial](1.Documents/Prototipa%C3%A7%C3%A3o.pdf).

## Como compilar

1. Abra a pasta [`2. APP/Inspecta`](2.%20APP/Inspecta) no Android Studio.
2. Instale o SDK Android 36 e o JDK 25 indicado em `gradle/gradle-daemon-jvm.properties`.
3. Configure o Firebase conforme a seção abaixo e sincronize o Gradle.
4. Use Android 13 ou superior. Autorize a câmera quando abrir o leitor de QR ou tirar a foto da inspeção.

Na pasta do aplicativo, execute:

```powershell
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest
```

No Linux ou macOS, use `./gradlew` com as mesmas tarefas. O APK de debug fica em `app/build/outputs/apk/debug/app-debug.apk`.

O build de debug e os seis testes unitários passaram na versão auditada da branch de integração.

## Configurar Firebase

1. No projeto Firebase da equipe, registre um app Android com o pacote `com.example.inspecta`.
2. Baixe `google-services.json` para `2. APP/Inspecta/app/google-services.json`. O arquivo é local e ignorado pelo Git.
3. Ative o provedor **E-mail/senha** em Authentication e crie um banco Cloud Firestore.
4. Publique as [regras](2.%20APP/Inspecta/firestore.checklists.rules) e os [índices](2.%20APP/Inspecta/firestore.indexes.json) no projeto da equipe. O [firebase.json](2.%20APP/Inspecta/firebase.json) reúne as referências usadas pela CLI.
5. Cadastre as contas de demonstração pelo app. O cadastro cria `usuarios/{uid}` com `perfil: Pendente`. Um administrador deve definir `perfil` como `Operador` ou `Supervisor` e conferir o campo `nome` no console.
6. Antes da apresentação, confirme que os dois perfis entram em aparelhos ou emuladores separados.

Com a CLI autenticada, execute a partir de `2. APP/Inspecta` usando o ID do ambiente de demonstração:

```powershell
firebase deploy --only firestore:rules,firestore:indexes --project ID_DO_PROJETO
```

### Contas de demonstração

| Perfil | E-mail de teste |
| --- | --- |
| Operador | `operador@teste.com` |
| Supervisor | `supervisor@teste.com` |

Use as senhas compartilhadas pela equipe em canal privado. Confirme que as contas existem no projeto Firebase selecionado e que os perfis estão atribuídos antes da demonstração.

### Cloudinary

A versão com Cloudinary pede uma foto para enviar cada nova inspeção. A imagem é enviada em JPEG e fica disponível no histórico e na revisão do supervisor.

O Gradle lê `cloudinaryCloudName` e `cloudinaryUploadPreset`. Para usar outro ambiente, defina as duas propriedades no `gradle.properties` pessoal do Gradle. O preset deve aceitar imagens em modo *Unsigned* e impedir IDs públicos definidos pelo cliente. A demonstração precisa usar as regras do Firestore da mesma versão do app.

## Dados e regras de negócio

| Coleção | Conteúdo |
| --- | --- |
| `usuarios/{uid}` | Nome e perfil administrado no Firebase. |
| `users/{uid}` | Perfis legados consultados por compatibilidade. |
| `checklists/{id}` e `versoes/{id}` | Modelos, itens críticos e versões anteriores de modelos publicados. |
| `maquinas/{id}` | Código, nome, setor, tipo e vínculo com o modelo. |
| `inspecoes/{id}` | Máquina, operador, data, itens e respostas do envio, observação, foto e dados da liberação. |
| `bloqueiosMaquinas/{id}` | Inspeção crítica que mantém a máquina bloqueada. |

Qualquer item não conforme exige observação preenchida. A falha crítica grava a inspeção e o bloqueio na mesma transação. Para liberar a máquina, o supervisor informa a justificativa e confirma a correção e a segurança. Um bloqueio pendente permanece na virada do dia. Sem bloqueio, a situação volta a **Sem inspeção** quando começa um novo dia sem registro. O app usa o fuso do aparelho para o dia e o mês.

## Histórias, quadro e revisão

O [GitHub Projects](https://github.com/users/au-pedroo/projects/2) reúne as histórias com responsáveis e as colunas **A fazer**, **Fazendo** e **Feito**. Cada issue contém seus critérios de aceite. O [histórico de PRs](https://github.com/au-pedroo/InspectorAPP/pulls?q=is%3Apr) registra as integrações e revisões.

| História | Issue |
| --- | --- |
| Modelos reutilizáveis | [#1](https://github.com/au-pedroo/InspectorAPP/issues/1) |
| Preenchimento da inspeção | [#2](https://github.com/au-pedroo/InspectorAPP/issues/2) |
| Observação da não conformidade | [#3](https://github.com/au-pedroo/InspectorAPP/issues/3) |
| Bloqueio e liberação | [#4](https://github.com/au-pedroo/InspectorAPP/issues/4) |
| Painel diário | [#5](https://github.com/au-pedroo/InspectorAPP/issues/5) |
| Histórico | [#6](https://github.com/au-pedroo/InspectorAPP/issues/6) |
| QR Code | [#7](https://github.com/au-pedroo/InspectorAPP/issues/7) |
| Indicador mensal | [#8](https://github.com/au-pedroo/InspectorAPP/issues/8) |

Links adicionais: [Histórias de usuário](1.Documents/Historias_de_usuario.md), [checklist de implementação](1.Documents/Checklist_entrega.md) e [repositório de origem](https://github.com/vitormessaggi/InspectorApp). O checklist de implementação contém anotações de uma etapa anterior. A situação atual da entrega está na tabela abaixo.

O histórico comprova PRs de autoria e aprovações de outros integrantes para os quatro membros. O [PR #15](https://github.com/au-pedroo/InspectorAPP/pull/15) foi mesclado sem aprovação registrada. Os [PRs #15](https://github.com/au-pedroo/InspectorAPP/pull/15) e [#16](https://github.com/au-pedroo/InspectorAPP/pull/16) levaram Cloudinary e QR Code para `feature/hu05-painel`. Na conferência desta entrega, a integração dessas alterações na `main` estava pendente.

## Checklist da entrega do Projeto 02

**Feito** indica evidência de implementação e validação local. **Parcial** indica implementação presente, com uma etapa de validação ou integração pendente.

| ID | Requisito | Situação e evidência |
| --- | --- | --- |
| NC1 | Cadastro, login, sessão e saída | **Parcial.** Fluxos implementados. Falta confirmar o acesso e a sessão das duas contas no Firebase de demonstração. |
| NC2 | Firestore e atualização automática | **Parcial.** Listeners presentes nas listas principais. Falta a execução simultânea em dois aparelhos com os dados da equipe. |
| NC3 | Regras de segurança por perfil | **Parcial.** Regras versionadas e bloqueio/liberação já exercitados em emulador. Falta confirmar a versão publicada no Firebase da equipe. |
| NC4 | Perfil administrado em `usuarios/{uid}` | **Feito.** O cadastro cria perfil pendente e a atribuição do papel é administrativa. |
| NC5 | RecyclerView e estados vazios | **Feito.** Catálogo, painel e histórico têm listas e mensagens sem dados. |
| NC6 | Formulários validados em português | **Feito.** Validação de campos nos formulários e testes das regras de inspeção. |
| NC7 | Preservação ao girar a tela | **Parcial.** Há restauração do estado dos formulários e das tarefas de inspeção. Falta repetir o ensaio de rotação com preenchimento em andamento. |
| NC8 | README, equipe, prints, Firebase e contas de teste | **Parcial.** README e capturas presentes, com `google-services.json` ignorado. A disponibilidade das contas de demonstração precisa de confirmação. |
| C1 | Modelos por tipo com criticidade | **Parcial.** Cadastro, publicação e versionamento disponíveis. Falta ensaiar duas máquinas vinculadas ao mesmo modelo. |
| C2 | Checklist dinâmico por máquina | **Parcial.** Formulário renderizado em teste e envio condicionado a respostas completas. Falta o ensaio de preenchimento e envio em aparelho. |
| C3 | Observação obrigatória | **Parcial.** Validação na tela, na regra de negócio e no Firestore. Falta demonstrar a recusa com as regras do ambiente da equipe. |
| C4 | Bloqueio e liberação pelo supervisor | **Parcial.** Fluxo e concorrência exercitados em emulador. Falta o ensaio com os dois perfis na versão da entrega. |
| C5 | Situação diária por máquina | **Parcial.** Painel e regra de situação implementados. Falta demonstrar a atualização ao vivo e a virada do dia em dois aparelhos. |
| C6 | Histórico por máquina | **Parcial.** Lista, detalhes, operador e data implementados. Falta conferir registros novos, antigos e estado vazio com os dados de demonstração. |

Os complementos da entrega são foto no Cloudinary, seleção por QR e indicador mensal. A geração e a decodificação do QR passaram no teste unitário, com o encaminhamento do leitor testado separadamente. O upload real de foto e a conferência do indicador com dados da equipe ainda precisam de ensaio.

## Roteiro para a apresentação

1. No aparelho do supervisor, mostrar a situação de uma máquina sem inspeção.
2. No aparelho do operador, selecionar a máquina, responder tudo como conforme, tirar a foto e enviar. Conferir **Liberada** no painel.
3. Em outra máquina, marcar um item crítico como não conforme e tentar enviar sem observação. Mostrar a recusa.
4. Preencher a observação e enviar. Conferir **Bloqueada** no painel.
5. Como supervisor, revisar o registro, justificar e confirmar a liberação. Abrir o histórico e conferir operador, data e respostas.

Para concluir a entrega acadêmica, disponibilize o APK de debug gerado da versão final, os slides em PDF e um link acessível ao vídeo da demonstração. Consulte [Releases](https://github.com/au-pedroo/InspectorAPP/releases) para os pacotes publicados.

## Referências técnicas

- [ZXing Android Embedded](https://github.com/journeyapps/zxing-android-embedded)
- [Regras de segurança do Cloud Firestore](https://firebase.google.com/docs/firestore/security/rules-conditions)

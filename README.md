# InspectorAPP
Aplicativo Android em Java para inspeções pré-turno de máquinas industriais, utilizando Firebase.

## Recursos

- Modelos de checklist por tipo de máquina, com itens críticos e não críticos, rascunho, publicação e versões anteriores.
- Cadastro de máquinas com código, nome, setor e vínculo a um modelo compartilhado.
- Formulário dinâmico, observação obrigatória para não conformidades e bloqueio persistente por falha crítica.
- Painel diário com Liberada, Bloqueada e Sem inspeção, atualizado em tempo real e com filtro por situação.
- Histórico com operador, data, respostas, observação e justificativa de liberação.
- Cadastro e login por e-mail e senha, sessão persistente, recuperação de senha e saída.
- Geração e exportação do QR de cada máquina em PNG e leitura pela câmera com ZXing. O conteúdo do QR deve ser o código exato da máquina cadastrada.
- Percentual de itens conformes por setor e mês.

## QR Code das máquinas

No cadastro ou no painel de situação, abra o QR da máquina e salve a imagem em PNG. No menu do operador, leia o QR pela câmera para abrir a inspeção da máquina correspondente. Se o código for desconhecido, o app mostra um aviso e permite selecionar a máquina pela lista.

## Fotos das inspeções

O operador tira uma foto com a câmera antes de enviar a inspeção. O app envia a imagem em JPEG, reduz fotos grandes quando necessário e exibe a foto no histórico e na revisão do supervisor. As inspeções antigas continuam disponíveis no histórico. Quem tem o link de entrega pode abrir a imagem no Cloudinary.

O `gradle.properties` do projeto define `cloudinaryCloudName` e `cloudinaryUploadPreset`. Para usar outro ambiente, informe as duas propriedades no `gradle.properties` do diretório pessoal do Gradle. O preset de upload deve ser do tipo *Unsigned*, aceitar imagens e impedir IDs públicos definidos pelo cliente.

O envio exige a configuração do Cloudinary e uma foto válida. Use as regras atualizadas de `firestore.checklists.rules` no ambiente Firebase da equipe.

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

Com a CLI do Firebase autenticada, a publicação das regras e dos índices pode ser feita por `firebase deploy --only firestore:rules,firestore:indexes --project ID_DO_PROJETO`, dentro de `2. APP/Inspecta`.
A publicação das novas regras ainda precisa ser confirmada no ambiente da equipe.

### Contas de demonstração

| Perfil | Situação |
|---|---|
| Operador | E-mail de teste ainda não informado |
| Supervisor | E-mail de teste ainda não informado |

As contas reais e as respectivas credenciais de teste devem ser definidas pela equipe antes da apresentação.

### Arquivo de configuração no Git

Mantenha `app/google-services.json` no ambiente local. O Git ignora esse arquivo neste repositório.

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

## Validação e entrega

As histórias com critérios de aceite estão em [Histórias de usuário](1.Documents/Historias_de_usuario.md).
O roteiro e o checklist da entrega estão em [Checklist de entrega](1.Documents/Checklist_entrega.md).
Os testes automatizados de regras de negócio estão em `RegrasInspecaoTest.java`.

Execute o build de debug e os testes unitários antes da entrega. Valide as regras e os critérios de aceite no ambiente da equipe.

## Trabalho em equipe

Cada história deve ter uma issue com responsável no GitHub Projects, nas colunas A fazer, Fazendo e Feito. Uma branch por história deve entrar por PR com referência à issue e aprovação de outro integrante. Revisões e aprovações precisam ser realizadas pelos integrantes.

## Referências técnicas

- [ZXing Android Embedded](https://github.com/journeyapps/zxing-android-embedded)
- [Condições das regras do Firestore](https://firebase.google.com/docs/firestore/security/rules-conditions)

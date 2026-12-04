# PassDraft by KoreLabs

Cofre pessoal para senhas, tokens, cartões e acessos SSH. Este repositório distribui somente aplicações; o código-fonte do
ecossistema KoreDraft permanece privado. Página do produto: https://koredraft.com/produtos/passdraft/

Está em fase inicial e ainda não passou por uma revisão de segurança independente. Guarde uma cópia cifrada à parte.

## Windows x64

Extraia o ZIP antes de executar. Requer Windows 10/11 e Microsoft Edge WebView2 Runtime. Cada ZIP traz `README.txt`, o
programa e `SHA256SUMS.txt`. Assinatura autoassinada: o Windows pode mostrar avisos.

- `PassDraft_0.1.10_windows-x64_installer.zip` — SHA-256 `2280bc8fac2a04c5b5c739c768a04e99e8c36410c9574bfe26d255c682055ed3`
- `PassDraft_0.1.10_windows-x64_portable.zip` — SHA-256 `8faeb71342d8b45c6e9f5480504c69ee03dfcd8d3614a209e17e1459452ede75`

## Linux x64

Pacote para Debian 12 ou derivadas compatíveis, e AppImage portátil (`chmod +x` e abrir). Sem assinatura.
Para continuar com a sessão iniciada é preciso um cofre de senhas do sistema (Secret Service) desbloqueado.

- `PassDraft_0.1.10_amd64.deb` — SHA-256 `8c8729ca8e4462aa32da16ff9d3e4906b27a4c2946895cbb1a8b1f92699fff9d`
- `PassDraft_0.1.10_amd64.AppImage` — SHA-256 `b4f920ceb063d09e300b25c7e769856c4b778f37dc33325578a2506bc5ad3a88`

## Atualizações

A instalação Windows e o AppImage avisam quando há versão nova e atualizam-se com pacotes assinados. O ZIP portátil
e o `.deb` continuam manuais. As pré-versões com o sufixo `-qua` ligam-se ao ambiente de testes.

## Prévia QUA (ambiente de testes)

PassDraft 0.1.9-qua liga-se ao ambiente de validação QUA, não a produção: não guarde nela segredos reais. Partilha o perfil do
computador com a versão de produção.

- `PassDraft_0.1.9-qua_windows-x64_installer.zip` — SHA-256 `194dc077bb9377ca6fe2e69f40958c71e7b9dfe4bad94055b565a63bfd9f8e35`
- `PassDraft_0.1.9-qua_windows-x64_portable.zip` — SHA-256 `b514d2360d557488fcb21b54d1ff3a507b03be97422ab8ac28ba1f1798ca4551`
- `PassDraft_0.1.9-qua_amd64.deb` — SHA-256 `da09f7ef1c341108e1b7a64056aa1ca65256b06a74eba0ce5cfdd5a94becb9a7`
- `PassDraft_0.1.9-qua_amd64.AppImage` — SHA-256 `9b9cd28d70d0f026c6cc96526500a956d6143316061b7f80a60d5360202f5a02`
